# Research: sources/linux/security/landlock/errata/abi-6.h

## Purpose
Documents and registers Landlock erratum 2 for ABI 6, covering a user-visible semantic fix associated with this ABI generation.

## Important APIs and Data Structures
- Emits `LANDLOCK_ERRATUM(2)` in the ABI 6 inclusion context.
- The documentation block records the erratum rationale and impact for userspace feature detection.

## Control Flow
`errata.h` includes this file while building `landlock_errata_init[]` for ABI 6. During setup, the entry sets bit 1 in `landlock_errata` if ABI 6 is within the supported ABI range.

## Dependencies
Depends on `LANDLOCK_ERRATUM` and the current `LANDLOCK_ERRATA_ABI` macro from `errata.h`.

## Integration Points
Integrated through `setup.c` errata computation and UAPI-facing Landlock ABI/errata reporting outside this file subset.

## Risks
Erratum numbering and ABI association are observable by userspace and must not be renumbered. The documentation must stay matched to the actual fix carried by the tree.

## Test/Build Signals
Compile-time signal is successful inclusion in the initializer. Runtime signal is bit 1 in `landlock_errata` when ABI 6 errata apply.
