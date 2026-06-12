# Research: sources/linux/drivers/s390/cio/idset.h

## Purpose
`idset.h` declares the opaque subchannel-ID bitmap set API implemented by `idset.c`.

## Important APIs and Data Structures
- Forward-declares `struct idset` to hide bitmap layout.
- Declares allocation, free, fill, add, delete, subsequent-delete, contains, empty, and union operations for subchannel ID sets.

## Control Flow
- This header has no control flow; it defines the callable interface for CSS code.
- Opaque typing enforces that users manipulate sets only through the provided helpers.

## Dependencies
- Includes `<asm/schid.h>` for `struct subchannel_id`.
- Requires `idset.c` for implementation.

## Integration Points
- CSS scanning code can include this header without depending on bitmap internals.
- The API is specialized to subchannels rather than arbitrary IDs, via `idset_sch_*` names and `struct subchannel_id` parameters.

## Risks
- The header does not document caller locking or bounds requirements; users must infer them from context or implementation.
- Since allocation can fail, all users of `idset_sch_new()` need NULL handling.

## Test/Build Signals
- Header build checks should verify it compiles standalone after `struct subchannel_id` is available.
- API tests are covered through `idset.c` behavior.
