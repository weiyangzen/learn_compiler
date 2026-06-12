# Research: sources/linux/arch/mips/loongson64/smp.h

## Purpose
- Defines the Loongson64 legacy SMP mailbox register layout used by the SMP implementation.

## Important APIs/Data Structures
- Declares `smp_group[4]` bases and derives `SMP_CORE_GROUP{0..3}_BASE` macros.
- Defines per-core offsets and mailbox/IPI register offsets such as `STATUS0`, `EN0`, `SET0`, `CLEAR0`, and `BUF`.

## Control Flow
- No executable logic is present; the header is a pure hardware layout contract used to synthesize MMIO addresses in `smp.c`.

## Dependencies
- Consumed directly by `loongson64/smp.c` and only meaningful for the legacy mailbox backend.

## Integration Points
- Encodes the address arithmetic required to send IPIs and bootstrap secondary CPUs on older Loongson64 hardware.

## Risks
- A single wrong offset would break SMP bring-up or IPI delivery while still compiling cleanly.

## Test/Build Signals
- Validation is indirect through functioning SMP initialization and mailbox-driven secondary boot on legacy IPI systems.
