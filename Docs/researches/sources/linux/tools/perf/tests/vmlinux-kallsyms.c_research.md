# Research: sources/linux/tools/perf/tests/vmlinux-kallsyms.c

## Purpose
This file implements the `vmlinux symtab matches kallsyms` perf test. It compares kernel symbols loaded from a matching vmlinux image against symbols loaded from `/proc/kallsyms`, accounting for relocation, aliases, hidden symbols, and architecture-specific naming differences.

## Important APIs/data structures
Important perf structures are `struct machine`, `struct maps`, `struct map`, `struct dso`, and `struct symbol`. `is_ignored_symbol()` filters symbols that are expected to differ or not appear in kallsyms. Callback state is carried in `struct test__vmlinux_matches_kallsyms_cb_args`, which stores the kallsyms machine, vmlinux map, and warning state. Main APIs include `machine__init()`, `machine__create_kernel_maps()`, `machine__load_kallsyms()`, `machine__load_vmlinux_path()`, `machine__find_kernel_symbol()`, `maps__for_each_map()`, and `map__for_each_symbol()`.

## Control flow
The test initializes separate machines for kallsyms and vmlinux, creates kernel maps, loads `/proc/kallsyms`, locates and loads a matching vmlinux, then walks vmlinux symbols. For each non-empty symbol it unmapped addresses to runtime memory addresses, looks for the corresponding kallsyms symbol, compares names through `arch__compare_symbol_names()`, tolerates end-address skew smaller than one page, and ignores expected hidden or generated symbols. In verbose mode, three callbacks print maps only in vmlinux, maps with different kallsyms names, and maps only in kallsyms.

## Dependencies
The test depends on live `/proc/kallsyms`, availability of a matching vmlinux file in perf's search path, kernel map creation, architecture comparison helpers, red-black-tree symbol storage, and `page_size` from internal lib support.

## Integration points
`DEFINE_SUITE("vmlinux symtab matches kallsyms", vmlinux_matches_kallsyms)` registers the test. It exercises perf symbol loading, kernel relocation handling, module map construction, kallsyms parsing, and DSO name matching.

## Risks
The test is highly environment-dependent and can skip when kernel maps, kallsyms, or matching vmlinux are unavailable. False positives are possible when kallsyms hides symbols, linker-generated names vary, or module maps differ. The ignore lists are architecture-sensitive and must track kernel/linker naming changes.

## Test/build signals
A successful run returns zero after all required vmlinux symbols are found or tolerated. Missing kernel map or kallsyms support commonly yields `TEST_SKIP`. Verbose mode provides diagnostic map differences without necessarily changing the pass/fail result.
