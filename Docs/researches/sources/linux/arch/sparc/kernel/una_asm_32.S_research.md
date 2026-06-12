# Research: sources/linux/arch/sparc/kernel/una_asm_32.S

## Purpose
This file provides SPARC32 assembly helpers for emulating unaligned integer loads and stores used by the C misalignment handler.

## Important APIs/Data Structures
- Exported helpers: `__do_int_store` and `do_int_load`.
- Local fixup return point: `retl_efault`.
- Embedded `__ex_table` entries map faulting byte loads/stores to `retl_efault`.

## Control Flow
- `__do_int_store` loads the source value, selects 2/4/8-byte format, and writes bytes one at a time in big-endian order.
- `do_int_load` reads bytes from the unaligned source, reconstructs 2/4/8-byte values, optionally sign-extends narrow loads, and writes the result to the destination register slot.
- Any byte access fault is redirected by the exception table so the helper returns `-EFAULT` instead of taking a fatal trap.

## Dependencies
- Called from `unaligned_32.c`.
- Uses Linux `-EFAULT` and the kernel exception-table mechanism.

## Integration Points
- `kernel_unaligned_trap()` in `unaligned_32.c` uses these helpers to emulate safe integer accesses inside the kernel.
- Return codes feed back into higher-level fault fixup logic that may consult exception tables for the original instruction.

## Risks
- Byte order, sign-extension, and 8-byte split handling must match SPARC32 expectations exactly.
- The helper assumes destination/source pointers point at kernel-visible storage prepared by the C caller.
- Missing or stale exception-table entries would turn recoverable copy faults into crashes.

## Test/Build Signals
- This file is architecture-specific and only useful for SPARC32 builds.
- The explicit `__ex_table` section is the main robustness signal: it is designed to be exercised by fault-injection or bad-pointer paths.

