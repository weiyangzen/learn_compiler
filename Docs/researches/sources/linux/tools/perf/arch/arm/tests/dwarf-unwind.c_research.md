# Research: sources/linux/tools/perf/arch/arm/tests/dwarf-unwind.c

## Purpose
Builds an ARM-specific synthetic perf sample for DWARF unwind testing by capturing registers and copying the user stack.

## Important APIs/Data Structures
- `STACK_SIZE` limits copied stack bytes to 8192.
- `sample_ustack()` allocates a stack buffer, finds the stack map for SP, copies stack bytes, and fills `sample->user_stack`.
- `test__arch_unwind_sample()` allocates register storage, calls `perf_regs_load()`, fills `regs_dump`, and delegates stack capture.

## Control Flow
The test allocates zeroed registers, captures live registers through assembly, marks ABI/mask, locates the current stack mapping from the thread maps, copies up to 8 KiB from SP, and returns success/failure.

## Dependencies
Depends on ARM perf register definitions, map/thread APIs, perf sample structures, debug logging, and `perf_regs_load()` from `regs_load.S`.

## Integration Points
Used by the common DWARF unwind test suite when ARM unwind support is enabled.

## Risks
Copying from the live stack assumes the SP map is available and readable. Allocated buffers are attached to the sample and ownership must be handled by the test framework.

## Test/Build Signals
Failures log allocation or stack-map lookup messages. Passing unwind tests validate register ordering, ABI, and stack capture.
