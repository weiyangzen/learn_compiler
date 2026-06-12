# Research: sources/linux/arch/loongarch/lib/unaligned.S

## Purpose
This assembly file provides fault-tolerant bytewise helpers for reading and writing misaligned values, used by the higher-level unaligned access emulation path.

## Important APIs/Data Structures
The two public entry points are `unaligned_read(void *addr, void *value, unsigned long n, bool sign)` and `unaligned_write(void *addr, unsigned long value, unsigned long n)`. Exception-table fixups redirect faults to a common `-EFAULT` return path.

## Control Flow
`unaligned_read` walks the source bytes from the end toward the beginning, optionally sign-extending the most significant byte, shifts each byte into position, ORs them into an accumulator, and stores the final assembled value. `unaligned_write` extracts successive low-order bytes from the input value and stores them one by one. Both return zero on success or `-EFAULT` when an exception-table fixup catches a fault.

## Dependencies
It depends on extable support, ABI width macros (`LONG_*`, `PTR_*`), and architecture errno definitions.

## Integration Points
`kernel/unaligned.c` calls these helpers to emulate faulting guest or kernel misaligned accesses in a way that can still respect page faults.

## Risks
These helpers are tiny but correctness-critical because they define the actual byte order and sign-extension behavior of emulated unaligned accesses. Any mismatch with ISA semantics would propagate into every emulated unaligned load/store.

## Test/Build Signals
Successful assembly of extable annotations is the build signal. Runtime validation is correct value reconstruction and proper `-EFAULT` behavior on inaccessible addresses.
