# Graph Algorithms Coding Interview: Which 5 Algorithms Actually Get Asked? How Do You Spot a Graph Problem in Disguise? (With a DFS vs BFS Cheat Sheet and What Structured Prep Costs)

Graph algorithm interviews come down to five core algorithms: DFS, BFS, topological sort, Dijkstra, and connected components. The sixth skill, which most candidates never train, is recognizing when an unfamiliar problem is a graph problem at all. Arrays problems hand you an array. Graph problems hand you a 0/1 grid, a list of courses with prerequisites, a word list, or flight routes with prices, and expect you to see the graph yourself.

This guide covers the five algorithms with concrete decision rules, how to spot disguised graph problems, what Google, Amazon, Meta, and Uber each tend to ask, how to pick a graph representation, and an honest comparison of the free prep route versus a structured course like AlgoMonster.

## Quick take

If you keep freezing on problems that turn out to be graphs once you see the answer, your gap is usually pattern recognition, and a structured, pattern-first curriculum is the direct fix. AlgoMonster sells exactly that: a decision flowchart, a templates library of roughly 48 reusable patterns, and a curated set of 300 problems that each reinforce one pattern. There is no monthly plan, so expect to pay for a year (or lifetime) up front. 👉 See AlgoMonster's current plans and free tier on the official subscribe page

## Plans and pricing: what you can actually buy

AlgoMonster currently offers three options. Since prices on its own pages have disagreed at times and swing with seasonal sales, treat the numbers below as the most recent verified snapshot rather than a permanent price list.

| Plan | What you get | Price (as of Oct 2026) | Billing | Link |
| --- | --- | --- | --- | --- |
| Free | Limited lessons to try the format | $0 | None | [Start with the free tier](https://algo.monster?fpr=li69) |
| Pro Yearly | Full Pro content: Core Patterns, Company Question Banks, AI interview practice, Low-Level Design, Foundation, LLM courses | Around $99–$119 depending on which AlgoMonster page you check | Annual, no monthly option | [View the Pro Yearly plan](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same content, plus free updates, one payment, no renewals | $189 promotional, per an October 2026 third-party review; earlier breakdowns listed it much higher | One-time | [Check Pro Lifetime details](https://algo.monster/subscribe?fpr=li69) |

Three billing caveats worth knowing before you click buy:

- **No monthly plan exists.** Full access means committing to at least a year.
- A third-party review in October 2026 found the Terms and Conditions page had no refund, cancellation, or renewal section, and users on AlgoMonster's own forum report yearly renewals they did not expect. One user got a refund by emailing support; another reported no reply. If you buy Yearly, set a calendar reminder a week before renewal.
- Partner courses, such as Quant SWE Interview Prep, are sold separately and not part of Pro.

## The five algorithms and when to use each

Once you see every problem as states (nodes) connected by transitions (edges), the algorithm choice follows from what you need. Exploring all paths means DFS. Shortest unweighted distance means BFS. Ordering dependencies means topological sort. Shortest weighted distance means Dijkstra. Connected components counts separate groups.

**DFS vs BFS at a glance:**

| Feature | DFS | BFS |
| --- | --- | --- |
| Traversal order | Goes deep before backtracking | Visits vertices level by level |
| Data structure | Stack (or recursion) | Queue |
| Shortest path | Does not guarantee it | Finds shortest path in unweighted graphs |
| Memory usage | Usually lower | Usually higher |
| Common applications | Cycle detection, topological sorting | Shortest path, level-order traversal |

Why does BFS guarantee shortest paths in unweighted graphs? If every edge has equal weight, the first path to reach any node must be the shortest one. BFS exhausts every node at distance 1 before looking at distance 2, and so on. The moment edge weights vary, that guarantee dies, and you need Dijkstra.

The implementation difference between the two is just the container: swap the queue for a stack and BFS becomes DFS. For pure connectivity questions (counting islands, provinces), either traversal works and interviewers won't penalize either choice. The tiebreaker is when the problem is naturally about layers or minimum steps: shortest unweighted path, level-order traversal, nodes within distance K, minimum moves. Those are BFS problems.

**Dijkstra and Bellman-Ford.** Dijkstra finds single-source shortest paths on weighted graphs with non-negative weights, using a minimum priority queue to always settle the cheapest unsettled node. Its greedy settlement breaks with negative edge weights, because a negative edge can invalidate an already settled distance. Bellman-Ford relaxes all edges V−1 times at O(V·E) and stays correct with negative weights. Interviewers almost always specify non-negative weights when they expect Dijkstra; if the problem mentions negative weights or asks you to detect negative cycles, that is a Bellman-Ford signal.

**Topological sort.** A linear ordering of a DAG's vertices where every edge points forward, used for course scheduling and task dependencies. Kahn's algorithm (the BFS variant, driven by in-degrees) is the standard implementation. One detail that trips people up: the order is not unique. Both Kahn's and the DFS-based version can produce different valid orderings, and any order satisfying the dependency constraints is acceptable.

## How to spot a graph problem that never says "graph"

This is where most candidates lose the offer. A word ladder problem (transform "hit" to "cog" one letter at a time) becomes a graph where each word is a node and edges connect words differing by one letter, so shortest transformation means BFS. An island counting problem on a grid has land cells as nodes and adjacent land cells as edges, so counting separate groups becomes connected components via DFS or BFS. A cheapest flights problem with at most K stops is a weighted graph where cities are nodes and flights are edges, pointing to a modified Dijkstra or Bellman-Ford.

Harder questions go further out of their way to hide the structure: a build pipeline with circular dependencies, a payment network with suspicious relationships, a warehouse where robots navigate around obstacles. None of them mention vertices or edges. The transferable habit is asking two questions of any input: what are the states, and what moves you between them? Answer those and the algorithm picks itself.

## Who asks what: company preferences

Based on company tags across 450+ problems analyzed on one prep platform, Google, Amazon, Meta, and Uber all test graph algorithms heavily, but they lean differently:

| Company | Pattern |
| --- | --- |
| Google | Combines Dijkstra with extra constraints: minimum cost path, cheapest flights |
| Amazon | Broadest coverage, from grid connected components to dependency-style topological sort |
| Meta, Uber | BFS grid variants |

It helps to know why graphs matter to these companies in the first place. Uber routes drivers using graphs where nodes are locations and edges are possible paths. Google Search runs on PageRank, a graph-theory algorithm. Facebook and LinkedIn power "People You May Know" with social graphs, and Amazon and Netflix build recommendation systems where users and products (or movies) are nodes connected by purchases and ratings. Interview questions are usually simplified versions of the systems these companies actually run.

## Picking a representation: adjacency list vs matrix

| Operation | Adjacency List | Adjacency Matrix |
| --- | --- | --- |
| Space | O(V + E) | O(V²) |
| Check if two nodes are adjacent | O(deg(V)) | O(1) |
| Iterate a node's neighbors | O(deg(V)) | O(V) |

In most interview problems, an adjacency list is the preferred default for two reasons: it is more compact for sparse graphs, and if a node has a small degree, iterating its neighbors is much faster. The adjacency matrix earns its keep when you need constant-time edge checks or when the graph is dense. For grid problems, the grid itself is the graph, with neighbor lookups in O(1). One more thing that separates graphs from trees: a graph has no natural starting node, so you typically map all nodes into a hash-based structure for random access.

## The free route vs a structured course

You can absolutely prepare for graph questions for free. GeeksforGeeks maintains a curated list of 50 graph coding problems ordered easy to hard, covering Number of Islands, Course Schedule, Word Ladder, Dijkstra, Union-Find, cycle detection, and topological sort. Interviewing.io publishes a free graph guide aimed at senior engineers, with solid coverage of representations and problem-type mapping.

What the free route skips is the recognition step. Standard resources jump straight into how BFS works without teaching you that a grid traversal is a BFS problem or that a word ladder is a shortest path problem on an implicit graph. You end up memorizing implementations while the skill that decides the interview, reducing a strange problem to a graph, never gets drilled. That is the specific gap a pattern-first course fills, and it is the honest reason to consider paying. If you want to see whether that format works for you, the free tier costs nothing to test. 👉 Try AlgoMonster's free tier before deciding on a paid plan

## Which route should you take?

- **Interview within two weeks, fundamentals already solid:** work the free 50-problem list and skip the course. You need reps, not curriculum.
- **Keep freezing on problems that turn out to be graphs:** train the recognition step explicitly. Pro Yearly is the entry point; just calendar-reminder the renewal date.
- **Prepping slowly, or expect another job search later:** Pro Lifetime at the promotional price avoids renewals entirely, which also sidesteps the billing complaints above. 👉 Compare the Yearly and Lifetime options on AlgoMonster's subscribe page

One last check before paying either way: confirm the current price on the checkout page itself, since the number you see today may differ from any review or screenshot, including this one.
