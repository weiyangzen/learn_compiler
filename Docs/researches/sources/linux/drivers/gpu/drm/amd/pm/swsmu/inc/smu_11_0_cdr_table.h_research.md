# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_11_0_cdr_table.h

## Purpose
This header embeds SMU 11.0 CDR training PRBS data patterns for memory DQ toggling. It provides DBI and non-DBI 4096-byte pattern arrays intended to be copied or referenced by memory training/clock-data-recovery flows.

## Important APIs/Data Structures
- `NoDbiPrbs7[]`: static unsigned PRBS7 pattern data for non-DBI operation.
- `DbiPrbs7[]`: static unsigned PRBS7 pattern data for DBI operation.
- `#pragma pack(push, 1)`/`#pragma pack(pop)` brackets the table definitions.
- The file also preserves older 256-byte pattern variants in comments for reference.

## Control Flow
There is no executable logic. Inclusion creates translation-unit-local static arrays. Any runtime behavior depends on the including code selecting one of the arrays and programming/copying the pattern into hardware-visible memory.

## Dependencies
- Requires standard C unsigned integer semantics.
- Does not include other project headers; integration is by direct inclusion.
- The table comments state alignment expectations, but the arrays themselves do not carry an explicit alignment attribute.

## Integration Points
- Intended for SMU 11.0 memory or CDR programming paths that need PRBS7 DQ toggle data.
- Because the arrays are `static`, each including C file gets its own private copy.
- The data belongs to the lower-level PMFW/SMU memory-training interface rather than sysfs or user-facing power management.

## Risks
- Large static arrays in a header can duplicate storage in every including translation unit.
- The comment says 256-byte alignment, but the declarations do not enforce that alignment in C.
- Accidental edits to numeric pattern data are hard to review and can cause hardware training failures.

## Test/Build Signals
- Header-only data table; build signal is successful compilation of includers.
- There are no local assertions for array length or alignment, so runtime validation must come from the CDR/training user.
