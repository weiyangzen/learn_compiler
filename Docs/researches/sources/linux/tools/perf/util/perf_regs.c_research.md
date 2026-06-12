# Research: sources/linux/tools/perf/util/perf_regs.c

## Purpose
`perf_regs.c` provides architecture-neutral register helpers for perf by dispatching from ELF machine IDs to architecture-specific register implementations.

## Important APIs/Data Structures
- `perf_sdt_arg_parse_op()` rewrites SDT argument operands through architecture-specific parsers.
- `perf_intr_reg_mask()` and `perf_user_reg_mask()` return supported sampled-register masks.
- `perf_reg_name()` maps a perf register index to a display name.
- `perf_reg_value()` extracts one register value from a sparse `struct regs_dump` and caches the result.
- `perf_arch_reg_ip()` and `perf_arch_reg_sp()` return the architecture register IDs for instruction and stack pointers.

## Control Flow
Each exported architecture query switches on `e_machine` and calls the matching `__perf_*` backend for ARM, AArch64, C-SKY, LoongArch, MIPS, PowerPC, RISC-V, s390, or x86. Unknown machines log debug or error output and return empty masks, `"unknown"`, or zero. `perf_reg_value()` validates the requested bit, counts preceding enabled bits in `regs->mask`, caches the corresponding array slot, and returns the cached value.

## Dependencies
- ELF machine constants from `<elf.h>`.
- Architecture-specific backend declarations in `perf_regs.h`.
- `struct regs_dump` from `util/sample.h`.
- Perf debug logging from `debug.h`.

## Integration Points
- Used by perf sample display and DWARF/probe paths that need a common register abstraction.
- Bridges user-visible register names and masks to per-architecture files.
- Supports SDT probe argument conversion for architectures that need operand syntax normalization.

## Risks
- New architectures or new register sets require matching declarations and switch cases here; missing cases degrade to empty masks or zero IP/SP.
- `perf_reg_value()` assumes `regs->regs` is packed in ascending register-bit order.
- Register IDs must remain below `PERF_SAMPLE_REGS_CACHE_SIZE`; otherwise valid kernel ABI additions could fail until the cache size is updated.

## Test/Build Signals
- Build fails quickly if an architecture backend prototype is missing or a referenced ELF constant is unavailable.
- Runtime signals include correct register names in `perf script` and successful sampled-register decoding for user and interrupt samples.
- Unit coverage should exercise sparse masks, repeated cache hits, unknown machine IDs, and IP/SP lookup.
