# Research: sources/linux/drivers/s390/cio/chsc_sch.h

## Purpose
Defines the small private contract for the CHSC subchannel driver. It separates per-request completion/IRB storage from per-subchannel active request tracking.

## Important APIs/Data Structures
`struct chsc_request` contains a `completion` and copied `irb`. `struct chsc_private` stores the currently active request pointer for one CHSC subchannel.

## Control Flow
The header has no executable logic. `chsc_sch.c` initializes request completions before command start, stores the request pointer in `chsc_private`, and completes it from the subchannel interrupt handler.

## Dependencies
Relies on Linux completions and the s390 `struct irb` type being included by users of this header. The definitions are intentionally local to the CHSC subchannel implementation.

## Integration Points
Used by `chsc_subchannel_probe()`, `chsc_async()`, `chsc_subchannel_irq()`, remove handling, and the on-close ioctl path in `chsc_sch.c`.

## Risks
The active request pointer represents ownership across interrupt and process contexts; callers must clear it and maintain device references exactly once. The header does not encode locking requirements, so correctness relies on `chsc_sch.c` using subchannel locks and completions consistently.

## Test/Build Signals
Compile checks ensure the request/private structures match `chsc_sch.c`. Runtime signals are request completion on interrupts, graceful completion during removal, and no dangling active request after ioctl failures.
