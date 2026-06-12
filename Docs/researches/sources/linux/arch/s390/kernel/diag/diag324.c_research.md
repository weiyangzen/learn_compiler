# Research: sources/linux/arch/s390/kernel/diag/diag324.c

## Purpose
This file implements DIAG 0x324 access for power-information blocks (PIB) and provides cached ioctl backends for `/dev/diag`.

## Important APIs/data structures
The DIAG encoding uses `union diag324_response` and `union diag324_request`. Runtime state is held in `struct pib`, `struct pibdata`, the global `pibdata`, `pibmutex`, and delayed work `pibwork`. The exported backends are `diag324_pibbuf()` and `diag324_piblen()`, and initialization happens in `diag324_init()`.

## Control flow
`diag324_init()` validates feature availability through SCLP and DIAG subcodes 0 and 1, then records the PIB length. `diag324_pibbuf()` lazily allocates the cached PIB buffer, refreshes it on first use or once its expiry time passes, updates a sequence number, and copies the PIB plus sequence back to the user’s target buffer. `pib_update()` performs the actual DIAG subcode 2 call and translates return codes to Linux errors. A delayed-work handler frees the cached PIB buffer some time after expiry to bound memory retention.

## Dependencies
It depends on DIAG support, SCLP capability discovery, TOD/ktime conversion, vmalloc, workqueues, and the shared `/dev/diag` ioctl definitions.

## Integration points
Its primary integration point is the misc device in `diag_misc.c`. It also integrates with platform power-reading support that is advertised through SCLP and DIAG availability bits.

## Risks
The caching logic is subtle: PIB expiry, delayed free, and refresh sequencing must stay coherent under concurrent access. The code treats `-EBUSY` specially as a soft “reading unavailable” state, which callers need to understand. Feature discovery is all-or-nothing; if subcodes are absent, the entire interface is disabled.

## Test/build signals
There are no direct tests. Runtime validation depends on successful device init, correct reported PIB length, and stable sequence/caching behavior under repeated ioctl reads.
