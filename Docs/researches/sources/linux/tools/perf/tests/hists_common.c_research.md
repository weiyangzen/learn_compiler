# Research: sources/linux/tools/perf/tests/hists_common.c

## Purpose
This file provides the shared fake machine fixture for histogram tests. It constructs deterministic threads, memory mappings, DSOs, and symbols so hists tests can resolve synthetic samples without using real process state.

## Important APIs/data structures
The main public API is `setup_fake_machine(struct machines *)`. It uses `struct machine`, `struct thread`, `union perf_event` mmap records, `struct perf_sample`, `struct dso`, and `struct symbol`. Local tables define fake threads, mmap ranges, per-DSO symbol sets, and symbol metadata. `print_hists_in()` and `print_hists_out()` walk rbtree histogram roots for debug output.

## Control flow
`setup_fake_machine()` obtains the host machine, creates fake threads with comm names, feeds fake mmap events through `machine__process_mmap_event()`, creates DSOs, marks them loaded, and inserts symbols into each DSO. On allocation failure it deletes machine threads and returns `NULL`. The print helpers choose input or output histogram rbtrees and emit unfiltered entries.

## Dependencies
The fixture depends on perf machine, thread, map, DSO, symbol, sort, evsel, and event utilities. It also depends on constants declared in `hists_common.h`.

## Integration points
Consumers include `hists_filter.c`, `hists_link.c`, `hists_cumulate.c`, and `hists_output.c`. Those tests rely on identical fake addresses resolving to expected comm/DSO/symbol tuples.

## Risks
The fixture uses fixed addresses and overlapping symbol names across DSOs, so changes to map resolution, kernel map handling, or symbol ownership can break multiple tests. Cleanup responsibility is split: callers must exit `machines` and drop any cached sample references.

## Test/build signals
This file is not a standalone suite. Its build signal is successful linking into hists tests, and its runtime signal is whether dependent tests can resolve all fake samples and produce expected hist entries.
