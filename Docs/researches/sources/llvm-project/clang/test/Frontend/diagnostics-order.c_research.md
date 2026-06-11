# Research: sources/llvm-project/clang/test/Frontend/diagnostics-order.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/diagnostics-order.c`
Purpose: regression that notes stay adjacent to the command-line errors they explain. Symbols/config: invalid `-verify=-foo`, invalid `-std=bogus`, unsupported `-O999`. Deps/integration: diagnostic sorting/order. Risks/study: ordering affects usability of command-line diagnostics.
