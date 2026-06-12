# Research: sources/linux/tools/perf/arch/x86/tests/dwarf-unwind.c

## Purpose
- Creates a synthetic x86 perf sample with live registers and stack bytes for DWARF unwind testing.

## Important APIs/Data Structures
- `test__arch_unwind_sample()` fills user register dump metadata and stack dump data.
- `sample_ustack()` copies up to `STACK_SIZE` bytes from the map containing the sampled stack pointer.
- `perf_regs_load()` supplies the architecture register snapshot.

## Control Flow
- The test allocates a `PERF_REGS_MAX` register buffer, loads live registers, records ABI/mask metadata, then copies stack bytes from `PERF_REG_X86_SP`.
- When MemorySanitizer is enabled, the copied stack buffer is unpoisoned before unwinder use.

## Dependencies
- Depends on x86 perf register constants, thread maps, sample structures, and a linked `perf_regs_load()` implementation.
- Requires the current stack pointer to resolve in `thread__maps()`.

## Integration Points
- Used by the generic DWARF unwind test suite as the x86 sample provider.
- Exercises x86 register masks and stack-copy assumptions in perf's unwinder.

## Risks
- Stack-map lookup failure aborts sample creation.
- The sample uses live process stack bytes, so test stability relies on controlled unwinder expectations.

## Test/Build Signals
- Build signal is successful x86 perf test linkage with register-load support.
- Runtime signal is DWARF unwind tests successfully unwinding the synthesized sample.
