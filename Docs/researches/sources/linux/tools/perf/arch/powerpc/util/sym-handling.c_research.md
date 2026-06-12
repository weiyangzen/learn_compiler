# Research: sources/linux/tools/perf/arch/powerpc/util/sym-handling.c

## Purpose
- Implements PowerPC-specific symbol comparison, normalization, and probe-address adjustment rules.

## Important APIs/Data Structures
- `arch__choose_best_symbol()` prefers non-`SyS` syscall aliases and handles dot-prefixed symbols.
- `arch__compare_symbol_names()`, `_n()`, and `arch__normalize_symbol_name()` ignore leading dots for older ELF ABI variants.
- `arch__sym_update()` stores PowerPC64 ELF local-entry metadata in `symbol::arch_sym` when libelf is available.
- `arch__fix_tev_from_maps()` and `arch__post_process_probe_trace_events()` adjust probe trace events to local entry points on ELFv2.

## Control Flow
- Symbol selection strips an initial dot where needed, rejects syscall alias names, and otherwise keeps the first symbol.
- ELFv2 probe fixups skip explicit user offsets, handle kretprobe offset support, and add either the fixed kernel LEP offset or the symbol-derived local entry offset.
- Post-processing loads the target map, finds matching symbols for trace-event addresses, and applies the architecture fixup.

## Dependencies
- Depends on perf DSO, symbol, map, probe-event, and probe-file helpers.
- ELFv2 paths depend on `_CALL_ELF == 2`, optional libelf support, and PowerPC ELF local-entry semantics.

## Integration Points
- Used by perf symbol resolution and probe event generation on PowerPC.
- Keeps kprobes/uprobes aligned with PowerPC global/local entry point conventions.

## Risks
- Entry-point offsets are ABI-specific; wrong adjustment places probes at the wrong instruction.
- Conditional compilation means behavior differs substantially between ELF ABI and libelf configurations.
- Syscall alias filtering assumes current kernel symbol naming patterns.

## Test/Build Signals
- Build signal is successful PowerPC perf compilation across ABI variants.
- Runtime signal is probes landing on expected PowerPC local entry points and symbol lookup matching dot/non-dot names.
