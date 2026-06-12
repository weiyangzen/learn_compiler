# Research: sources/linux/security/landlock/errata/abi-1.h

## Purpose
Documents and registers Landlock erratum 3 for ABI 1: disconnected directory handling in path-based access evaluation.

## Important APIs and Data Structures
- Emits `LANDLOCK_ERRATUM(3)` while `LANDLOCK_ERRATA_ABI` is defined by `errata.h`.
- Documentation block explains the bind-mount disconnected-directory issue and its impact.

## Control Flow
When included by `errata.h` for ABI 1, this file appends one entry to `landlock_errata_init[]`. `setup.c` later turns that entry into a bit in `landlock_errata` if ABI 1 is supported.

## Dependencies
Depends on the macro definition from `errata.h`; it is not standalone.

## Integration Points
The fix relates to filesystem path walking in `fs.c`, especially disconnected roots and mount point hierarchy traversal.

## Risks
The erratum number must remain stable because userspace observes bit positions. Documentation and UAPI reporting must stay synchronized.

## Test/Build Signals
Build signal is successful macro expansion inside `landlock_errata_init[]`. Runtime signal is bit 2 set in `landlock_errata` when ABI 1 errata are applicable.
