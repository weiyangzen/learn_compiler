# Research: sources/linux/arch/xtensa/include/asm/traps.h

## Purpose
- Defines the per-CPU exception-dispatch tables and the C/assembly interface for Xtensa trap handling.

## Important APIs/Data Structures
- `struct exc_table` with kernel-stack pointer, double-exception save state, fixup handler slots, coprocessor-owner pointers, and fast/default exception-handler vectors.
- `trap_set_handler()`, `early_trap_init()`, `secondary_trap_init()`, `spill_registers()`, and declarations for fast handler entry points such as `fast_unaligned`, `fast_second_level_miss`, and `fast_coprocessor`.
- `struct debug_table` and `debug_exception()` for debug trap support.

## Control Flow
- `early_trap_init()` seeds a minimal `exc_table` with just enough fast-kernel handlers for early load/store or TLB-miss survival before the full trap setup runs.
- `spill_registers()` emits ABI-specific helper sequences to force live register windows to memory when code needs a stable frame image.

## Dependencies
- Depends on `asm/ptrace.h`, per-CPU support, and coprocessor-capability macros.

## Integration Points
- Shared directly by `entry.S`, `align.S`, `coprocessor.S`, the IRQ path, trap setup, and the S32C1I self-test that installs temporary handlers.

## Risks
- This is a central dispatch ABI between C and assembly; field reordering or handler-slot misunderstandings can break recovery from faults or double exceptions.

## Test/Build Signals
- Build signal is successful offset generation and handler linkage.
- Runtime signals are correct fast-path exception dispatch, recoverable fixups, and early-boot trap viability.
