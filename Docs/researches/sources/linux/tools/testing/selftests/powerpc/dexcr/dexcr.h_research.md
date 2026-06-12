# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/dexcr.h

## Purpose
Declares the shared DEXCR testing API, aspect metadata, bit masks, raw hash instruction encodings, and source selectors.

## Important APIs/Data Structures
Defines `DEXCR_PR_BIT`, aspect masks, `PPC_RAW_HASHST/HASHCHK`, `struct dexcr_aspect`, the `aspects[]` table, `enum dexcr_source`, and prototypes for DEXCR/prctl/hash helpers.

## Control Flow
No executable control flow beyond inline macro expansion and the static aspect table initialization included by consumers.

## Dependencies
Depends on `<stdbool.h>`, `<sys/prctl.h>`, `<sys/types.h>`, and `reg.h` for `__MASK`/SPR definitions.

## Integration Points
Included by DEXCR tests and tools to keep aspect names, prctl IDs, and helper prototypes consistent.

## Risks
The `aspects[]` table is defined in a header, so each translation unit gets its own static copy. Any mismatch with kernel prctl constants breaks both tests and tools.

## Test/Build Signals
Compile-time success of all DEXCR consumers is the build signal; runtime tests validate that table entries map to supported kernel behavior.
