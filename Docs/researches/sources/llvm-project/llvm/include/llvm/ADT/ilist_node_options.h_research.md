# Research: sources/llvm-project/llvm/include/llvm/ADT/ilist_node_options.h

Source group: `group-006156-99ca97b5d8b3`
Grouped report: `Docs/researches/groups/group-006156-99ca97b5d8b3_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/ilist_node_options.h`
Purpose: compile-time option system for intrusive list/node configuration. Important items are public option tags (`ilist_sentinel_tracking`, `ilist_tag`, `ilist_iterator_bits`, `ilist_parent`) and the extraction machinery (`extract_*`, `check_options`, `node_options`, `compute_node_options`) that turns an option pack into concrete types and flags. Dependencies include `llvm/Config/abi-breaking.h`, which feeds the default sentinel-tracking policy. Risks/study notes: ABI can silently differ across builds if sentinel tracking is left implicit, and unsupported options fail at compile time through `check_options`.
