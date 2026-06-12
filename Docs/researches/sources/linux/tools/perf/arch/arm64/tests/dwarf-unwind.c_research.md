# Research: sources/linux/tools/perf/arch/arm64/tests/dwarf-unwind.c

## Purpose
Builds an ARM64-specific synthetic perf sample for DWARF unwind testing by capturing registers and copying the user stack.

## Important APIs/Data Structures
- `STACK_SIZE` limits copied stack bytes to 8192.
- `sample_ustack()` locates SP in thread maps and fills `sample->user_stack`.
- `test__arch_unwind_sample()` allocates registers, calls `perf_regs_load()`, and fills `regs_dump` ABI/mask fields.

## Control Flow
The test captures live ARM64 registers into a zeroed array, marks the sample as 64-bit ABI with the full register mask, finds the stack mapping using `PERF_REG_ARM64_SP`, copies bounded stack bytes, and returns status.

## Dependencies
Depends on ARM64 perf register definitions, map/thread APIs, perf sample structures, debug logging, and assembly helper `perf_regs_load()`.

## Integration Points
Used by the common DWARF unwind perf test when ARM64 unwind support is enabled.

## Risks
Live stack copying depends on valid user mappings and sufficient permissions. Buffer ownership is transferred through the sample structure. Register ordering must match ARM64 UAPI constants.

## Test/Build Signals
Allocation/map failures emit debug logs. Passing DWARF unwind tests validate the register capture and stack sample shape.
