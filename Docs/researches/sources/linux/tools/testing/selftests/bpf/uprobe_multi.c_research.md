# Research: sources/linux/tools/testing/selftests/bpf/uprobe_multi.c

## Purpose
`uprobe_multi.c` is a target binary for uprobe-multi and USDT attachment selftests. It generates a very large number of weak functions and USDT probe sites, then exposes modes to call them or exercise build-id residency behavior.

## Important APIs/data structures
Macro families `F10`, `F100`, `F1000`, and `F10000` expand `DEF` and `CALL` patterns to define/call tens of thousands of weak functions named `uprobe_multi_func_*`. `bench()` calls 50,000 generated functions. `usdt()` triggers 50,000 `STAP_PROBE(test, usdt)` sites. `trigger_uprobe()` manipulates the page containing linker-provided `build_id_start`/`build_id_end` and calls weak `uprobe()`.

## Control flow
`main()` requires one mode argument: `bench`, `usdt`, `uprobe-paged-out`, or `uprobe-paged-in`. `bench` calls all generated functions, `usdt` executes all static probes, and the uprobe modes call `trigger_uprobe()` with build-id page eviction requested or skipped. `trigger_uprobe()` page-aligns the build-id address, uses `MADV_POPULATE_READ`, optionally loops on `MADV_PAGEOUT` plus `mincore()` until the page is nonresident, then calls `uprobe()`.

## Dependencies
It depends on libc, `sys/mman.h`, SystemTap `sdt.h`, linker symbols for build-id bounds, and kernel support for `MADV_POPULATE_READ`/`MADV_PAGEOUT` or the local numeric fallbacks.

## Integration points
BPF selftests attach uprobes/uretprobes or USDT probes to this binary to validate multi-attach scaling and build-id based attach behavior with resident or paged-out build-id memory.

## Risks
Macro expansion creates a very large object and symbol table, stressing compiler/linker resources. `madvise(MADV_PAGEOUT)` is best-effort, so the polling loop may not evict the page on all systems. The usage message omits the uprobe modes even though they are accepted. Weak functions can be optimized or linked in surprising ways if build flags change.

## Test/build signals
Build success indicates the compiler/linker can handle the generated symbols. Runtime success is mode-specific exit 0 after the chosen trigger path; invalid arguments print usage and return -1.
