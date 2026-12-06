# WordNet-Style Semantic Network

A from-first-principles project for modeling WordNet as a semantic graph and
studying the mathematical structure behind it. The goal is to make each design
choice explicit, implement core graph algorithms independently, compare them
with established libraries, and validate semantic measures against human
judgments.

> **Project status:** The current working example is
[`graph_algorithms.ipynb`](./graph_algorithms.ipynb). It implements adjacency
construction, degree calculation, Kahn's topological sort, and BFS
bipartiteness checking, then compares results with NetworkX. Building the
WordNet graph, computing semantic similarity, and evaluation are planned
extensions rather than completed features.

## The idea

Dictionaries organize words. WordNet organizes **senses** (synsets) and the
semantic relations between those senses. This distinction matters: a word may
have several meanings, so word-level synonymy is not necessarily transitive.
Synset membership, by contrast, groups synonymous words for a particular
sense.

The graph model is:

- **Nodes:** concepts represented by synsets, rather than raw word forms.
- **Edges:** typed semantic relations between concepts.
- **Direction:** determined by the relation's properties. Symmetric relations,
  such as antonymy or similarity, can be represented as undirected edges;
  asymmetric relations, such as hypernymy, meronymy, or entailment, are
  naturally directed.
- **Hierarchy:** the noun hypernym graph is a directed acyclic graph (DAG), not
  necessarily a tree. A concept can have multiple broader concepts
  (multiple inheritance).

Once constructed, the graph can support structural analysis (degree and
centrality, communities, and spectra) and semantic analysis (path-based and
information-content similarity). Those measures can then be evaluated against
human similarity judgments and, optionally, compared with neural embeddings.

## Mathematical perspective

The project treats implementation choices as claims to explain and test:

- **Set theory:** synsets group word forms by sense; typed edge sets define
  relation-specific subgraphs.
- **Graph theory:** hypernymy is a partial order represented by a DAG with
  possible multiple inheritance. Topological sorting checks the acyclic
  structure.
- **Linear algebra:** graph matrices and their spectra describe connectivity
  and global structure.
- **Probability and information theory:** information content can weight how
  informative a concept is when measuring semantic similarity.
- **Empirical validation:** computed similarity should be compared with
  annotated human judgments, not accepted on intuition alone.

## Current notebook

[`graph_algorithms.ipynb`](./graph_algorithms.ipynb) contains:

1. An edge-list-to-adjacency-list helper for directed and undirected graphs.
2. In-degree and out-degree calculations.
3. Kahn's algorithm for topological sorting, including cycle detection.
4. BFS two-coloring for checking whether an undirected graph is bipartite.
5. A small concept hierarchy and a bipartite graph example.
6. Comparisons with NetworkX's DAG, topological sorting, strongly connected
   component, and bipartiteness functions.

The examples use sets for neighbors, so a valid topological order may vary
between runs. The notebook checks the ordering property rather than expecting
one exact ordering.

## Requirements

- Python 3.13 or newer
- [uv](https://docs.astral.sh/uv/)
- NetworkX and NLTK (declared project dependencies)

## Setup

From the project directory:

```bash
uv sync
```

In VS Code, open `graph_algorithms.ipynb`, select the project's `.venv` Python
environment as the kernel, and run the cells from top to bottom. NLTK is
installed as a project dependency for the planned WordNet data work; the
current notebook does not need to download any NLTK corpora.

## Direction and relation semantics

Keep relations distinct rather than collapsing all links into one graph. For
example, a hypernym edge can consistently point from the more specific concept
to the broader concept. Antonymy is symmetric, while hypernymy is not. Relation
direction, graph selection, and edge interpretation should be documented
alongside any analysis that depends on them.

## Planned work

- Load WordNet synsets and selected lexical/semantic relations with NLTK.
- Build typed relation graphs and document node and edge semantics.
- Implement structural and semantic measures from first principles.
- Cross-check custom algorithms against NetworkX or other established
  implementations.
- Evaluate similarity measures against human judgments and report measurable
  results.
- Optionally compare graph-based measures with neural embedding baselines.

## Project goal

> I can design a semantic graph from first principles, implement the
> algorithms myself, check them against libraries, and defend each choice with
> a proof or a measurement.

## References

- [NetworkX documentation](https://networkx.org/en/)
- [NLTK Book](https://www.nltk.org/book/)