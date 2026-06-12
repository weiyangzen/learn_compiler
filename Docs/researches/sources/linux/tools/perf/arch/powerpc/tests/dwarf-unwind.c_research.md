# Research: sources/linux/tools/perf/arch/powerpc/tests/dwarf-unwind.c

## Purpose
- Creates a synthetic PowerPC perf sample with user registers and stack bytes for DWARF unwind testing.

## Important APIs/Data Structures
- `test__arch_unwind_sample()` fills `perf_sample` user-register and stack-dump fields.
- `sample_ustack()` copies up to `STACK_SIZE` bytes from the current stack mapping.
- `perf_regs_load()` is the architecture assembly helper used to snapshot registers.

## Control Flow
- The test allocates a register buffer, loads live PowerPC registers, records ABI and mask metadata, then copies stack bytes starting at `PERF_REG_POWERPC_R1`.
- The stack copy is bounded by both the containing map end and the fixed 8192-byte buffer.

## Dependencies
- Depends on PowerPC register constants, thread maps, perf sample structures, and the assembly `perf_regs_load()` implementation.
- Requires the stack pointer to resolve to a user map in `thread__maps()`.

## Integration Points
- Used by the generic DWARF unwind test suite as the PowerPC sample provider.
- Exercises perf's unwinder with architecture-accurate register masks and stack data.

## Risks
- Failure to find the stack map aborts the sample and can reflect test harness mapping setup rather than unwinder logic.
- The copied stack can contain volatile live data, so tests must avoid relying on unrelated stack contents.

## Test/Build Signals
- Build signal is PowerPC perf tests linking C code with `regs_load.S`.
- Runtime signal is the DWARF unwind test obtaining a valid sample and unwinding it successfully.
