# Research: sources/linux/tools/perf/arch/x86/util/machine.c

## Purpose
This file adds x86_64-specific extra kernel maps for entry trampoline symbols. It lets perf create synthetic kernel maps for trampoline pages discovered in kallsyms so symbolization can account for those execution ranges.

## Important APIs/Data Structures
- `machine__create_extra_kernel_maps(struct machine *machine, struct dso *kernel)` is the exported x86 hook under `__x86_64__`.
- `struct extra_kernel_map_info` accumulates discovered trampoline ranges and the `_entry_trampoline` base.
- `add_extra_kernel_map()` grows the dynamic map array and records start/end/pgoff/name.
- `find_extra_kernel_maps()` is the `kallsyms__parse()` callback.

## Control Flow
The exported function obtains the machine's kallsyms filename and returns early for restricted `/proc/kallsyms` access. It parses kallsyms, recording the global `_entry_trampoline` address and adding one page-sized map for each `is_entry_trampoline(name)` symbol. If the base trampoline symbol was found, it rewrites each collected map's `pgoff` to that base and calls `machine__create_extra_kernel_map()`. The count of mapped trampolines is stored in `machine->trampolines_mapped` before local allocation cleanup.

## Dependencies
The code depends on perf machine/map/symbol utilities, kallsyms parsing helpers, ELF binding conversion via `kallsyms2elf_binding()`, `is_entry_trampoline()`, and the global `page_size`.

## Integration Points
The perf machine setup path can call this architecture hook after kernel DSO discovery. Extra maps are attached through the generic `machine__create_extra_kernel_map()` API and later participate in address-to-symbol resolution.

## Risks
This implementation only exists for `__x86_64__`; other x86 builds get no code from this file. It assumes each trampoline map is exactly one page and that `_entry_trampoline` is present before maps are useful. A realloc failure aborts map creation with `-1`, and restricted kallsyms silently disables the feature.

## Test/Build Signals
Build signal is successful x86_64 perf util compilation. Runtime signals include nonzero `machine->trampolines_mapped` when readable kallsyms exposes entry trampoline symbols, and correct symbolization of trampoline addresses. Restricted kallsyms environments should return success without extra maps.
