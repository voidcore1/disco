# CS F222 Compre: PYQ Analysis + Night Plan (exam Thu 3 Dec)

## What was analysed
| Paper | Source | Format | In-syllabus? |
|---|---|---|---|
| 2024-25 | pyq/ raw (Part A) + typed doc (Part B) | A 40M closed 90 min + B 40M open 90 min | Yes. **Same format as tomorrow most likely** |
| 2023-24 | pyq/ raw | A ~60M closed + B 20M open, 3 h | Yes |
| 2022-23 | pyq/ (scan, OCR) | Open-book part, 40M | Yes |
| 2021-22 | typed doc | A 70M + B 65M | Yes |
| 2018-19 | pyq/ (scan, OCR) | Open-book part, 40M | Yes |
| 2017-18 | pyq/ raw | 30 MCQ + 60M short, all closed | **Mostly old syllabus** (generating functions, recurrences, big-O, FSA, groups). Only use its relations/graph MCQs |

## Marks share by topic (2018, 2021-24, ~375 marks total)
| Rank | Topic | ~Marks | Share | Every recent paper? |
|---|---|---|---|---|
| 1 | **Colouring**: vertex + edge, scheduling, register allocation, χ ≥ n/α, bipartite ⇔ 2-col, clique | ~58 | **16%** | Yes |
| 2 | **Shortest paths**: Dijkstra (+halt time, bottleneck, fails w/ neg edge), Bellman-Ford table | ~48 | **13%** | Yes |
| 3 | **Relations**: classify, equivalence classes, closures, posets/Hasse/lattice | ~42 | 11% | Yes |
| 4 | **Connectivity + modelling**: components, counting objects, cut edge, strong orientation, Aʳ walks, (n−1)(n−2)/2 | ~40 | 11% | Yes |
| 5 | **Spanning trees**: BFS/DFS trees + numbering, Kruskal/Prim, count MSTs, branch/chord, 2nd-best MST | ~38 | 11% | Yes |
| 6 | **Induction / recursive defs / structural induction** | ~37 | 10% | Yes |
| 7 | **Trees**: prefix/postfix eval, expression trees, traversals, tree from traversals, m-ary counting, b(n) | ~34 | 9% | Yes |
| 8 | Graph basics, isomorphism, counting graphs, bipartite edge bound n²/4 | ~24 | 6% | Mostly |
| 9 | Planarity: Euler formula regions, e ≤ 3v−6, Kuratowski | ~16 | 4% | Mostly |
| 10 | Euler / Hamilton (Km,n conditions, Euler algorithm) | ~11 | 3% | Mostly |
| 11 | Matching (perfect, min-weight, complete matching def) | ~10 | 3% | Mostly |
| 12 | Sets, logic, functions | ~5 | **1%** | Rarely |

### Key findings
1. **Graphs ≈ 75% of marks.** Early topics: only relations + induction matter. Logic/sets/functions near zero.
2. **Part B (open book) is always the same shape:** story → model as graph (say V, E, weights) → run algorithm (often modified) → say when it fails. Seen:
   - count objects = components (2024), register allocation = colouring (2024), Bellman-Ford table (2024, 2021), Kruskal (2024), tree from post+inorder (2024)
   - strong orientation / one-way streets (2023), clique scheduling (2023)
   - committee meetings = colouring (2022), BFS/DFS trees of Kn, Qn (2022), b(n) binary tree recurrence (2022), recursive defs of strings (2022)
   - heaviest truck = bottleneck Dijkstra (2021), topo sort + matching (2021), equivalence closure (2021)
   - Dijkstra with halt time at vertices (2018), tournament = edge colouring (2018), relation classify (2018)
3. **Short proofs repeat** (Part A, closed): χ ≥ n/α, bipartite ⇔ 2-colourable, |t| ≤ 2^(h+1)−1 structural induction, bipartite ≤ n²/4 edges, WFF parentheses, branch/chord, >(n−1)(n−2)/2 ⇒ connected, regions bounded by 3 edges (e = 3v−6).
4. **Free marks every year:** prefix/postfix evaluation, prefix of an expression, expression tree drawing, preorder/postorder, full m-ary counts (n = mi+1, l = (m−1)i+1).
5. 2024 Part A had one algebraic system question (1M). Ignore groups/rings.

## Updated plan (8:30 PM → exam)
Page numbers = Full Revision. Fallbacks when too terse: New Topics doc (post-Quiz-3), Revision doc (R11–R13).

| Time | Block | Pages |
|---|---|---|
| 8:30–9:00 | Graph basics: degrees, handshake, special graphs, matrices, isomorphism (fast) | 19–22 |
| 9:00–9:40 | **Colouring** (vertex, χ bounds, cliques, greedy) + edge colouring + matching | 41–45 |
| 9:40–10:20 | **Dijkstra + Bellman-Ford** (do one full table each by hand) | 39–40 |
| 10:20–11:00 | **BFS/DFS, spanning trees, Kruskal/Prim** | 37–38 |
| 11:00–11:20 | Eat | |
| 11:20–11:50 | **Trees + traversals + prefix/postfix + m-ary counting** | 34–36 |
| 11:50–12:20 | Connectivity, cut edges, digraphs/SCC, Aʳ | 23–26 |
| 12:20–12:50 | Planarity + Euler/Hamilton (formulas + Km,n conditions) | 27–33 |
| 12:50–1:40 | **Relations, closures, equivalence, posets/lattices** | 11–18 |
| 1:40–2:10 | **Induction + recursive defs + structural induction** | 7–10 (skim 1–6 in 5 min) |
| 2:10–3:30 | Part J (all 11 methods) → **write Part B notebook** (list below) | Part J + Notebook.pdf |
| 3:30–5:00 | **2024-25 Part A**, closed, timed 90 min | Past Compres pp. 1–2 |
| 5:00–5:30 | Grade strictly vs Questions doc Section E; re-read weak topics | |
| 5:30–7:00 | **2024-25 Part B**, 90 min, notebook only; grade; patch notebook | Past Compres pp. 3–4 |
| 7:00–7:15 | Break | |
| 7:15–8:00 | 2023-24 Part A rapid (29 Qs, answers in Section E) | Past Compres pp. 5–6 |
| 8:00–8:30 | Short proofs from memory (list above) + p.46 checklist + 5 prefix/postfix | |
| 8:30 | Pack notebook (+ physical Rosen if you have it). Leave | |

If exam is 9:00 not 9:30: drop the 7:15 block.

### Part B notebook: copy in this priority order
1. Bellman-Ford: table format, edge order, n−1 rounds, negative-cycle check
2. Dijkstra: table + variants (halt time w(u,v)+q(v); bottleneck max-min; why fails with negative edge)
3. Colouring models: register allocation (live ranges → interference graph), interval rooms, committee/exam scheduling, tournament = edge colouring; always give colouring + lower bound (clique)
4. Counting components / objects (flood fill, O(n+m))
5. Kruskal + Prim: write each skip and why; cut property
6. Strong orientation (Robbins: no bridge; DFS tree edges down, back edges up)
7. Clique scheduling (2023 Part B Q2 method)
8. Topological sort (Kahn's algorithm) + 2-instructor matching version
9. Tree from postorder + inorder; b(n) = Σ b(k)·b(n−1−k) (Catalan: 1,1,2,5,14,42,132)
10. BFS/DFS trees of Kn (path for DFS, star for BFS) and Qn
11. Proof skeletons: induction, strong induction, structural induction

## Re-verified weightage (2 Dec, 10 PM): every question re-classified by hand
2018 and 2022 scans read directly; 2022 has no per-question marks, so 10 each assumed. 376 marks total (2018 40, 2021 135, 2022 40, 2023 81, 2024 80).

| Topic | All 5 papers | Last 2 papers (2023-24, 161M) |
|---|---|---|
| Colouring (vertex + edge, cliques) | 57.0 / 15.2% | 32.5 / **20.2%** |
| Shortest paths | 51.5 / 13.7% | 15.5 / 9.6% |
| Relations / posets / closures | 46.2 / 12.3% | 6.2 / **3.9%** (mostly 2021) |
| Induction / recursion | 39.0 / 10.4% | 11.0 / 6.8% |
| Connectivity + modelling | 38.5 / 10.2% | 28.5 / **17.7%** |
| Spanning trees, BFS/DFS, MST | 38.5 / 10.2% | 18.5 / 11.5% |
| Trees, traversals, prefix/postfix | 28.6 / 7.6% | 15.6 / 9.7% |
| Basics / isomorphism / counting | 23.7 / 6.3% | 8.7 / 5.4% |
| Planarity | 17.5 / 4.7% | 7.0 / 4.3% |
| Matching | 13.2 / 3.5% | 5.2 / 3.2% |
| Sets / logic / misc proofs | 11.2 / 3.0% | 9.2 / 5.7% |
| Euler / Hamilton | 11.0 / 2.9% | 3.0 / 1.9% |

Conclusion: the earlier table was right to within about 1.5 points per topic. Corrections: relations 12% (not 11), trees 8% (not 9), sets/logic/misc 3% (not 1). Trend: relations fell sharply in the last two papers; colouring and connectivity/modelling rose.
