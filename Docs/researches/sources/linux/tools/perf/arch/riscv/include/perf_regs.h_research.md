# Research: sources/linux/tools/perf/arch/riscv/include/perf_regs.h

## Purpose
- Provides perf's architecture-local sampled-register constants for RISC-V.

## Important APIs/Data Structures
- `PERF_REGS_MAX` maps perf's user-register count to `PERF_REG_RISCV_MAX` from the architecture UAPI header.
- `PERF_REGS_MASK` exposes the valid sampled-register bitmask using ``(1ULL << PERF_REG_RISCV_MAX) - 1``.
- The header includes `<linux/types.h>` and the matching kernel UAPI `asm/perf_regs.h`.
- `PERF_SAMPLE_REGS_ABI` is set to `PERF_SAMPLE_REGS_ABI_64 for `__riscv_xlen == 64`, PERF_SAMPLE_REGS_ABI_32 for 32-bit, otherwise PERF_SAMPLE_REGS_NONE` for sampled user register dumps.

## Control Flow
- This is a declarative header: consumers include it to size register arrays, build sample masks, and interpret ABI width.
- Preprocessor conditionals, where present, choose ABI or supported masks at compile time.

## Dependencies
- Depends on the RISC-V UAPI `perf_regs.h` for register numbering.
- Used by perf unwind tests, register dump code, and libunwind architecture adapters.

## Integration Points
- Integrates with `perf_sample__user_regs()`, DWARF unwind helpers, and tests that allocate `PERF_REGS_MAX` slots.
- The mask is part of the contract between perf's user-space tools and kernel perf sample register IDs.

## Risks
- A mismatch with the UAPI register enum can make perf read or report the wrong register slots.
- Bit shifts assume the maximum register enum fits in a 64-bit mask.

## Test/Build Signals
- Build failures in architecture perf tests or unwind code indicate stale register constants.
- Runtime unwind/register tests validate that sampled register masks match actual saved registers.
