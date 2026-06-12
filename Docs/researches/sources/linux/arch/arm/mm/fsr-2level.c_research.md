# Research: sources/linux/arch/arm/mm/fsr-2level.c

## Purpose
- Defines the ARM two-level page-table fault-status decode table used by the generic abort handlers to map FSR codes onto handler functions and signal metadata.

## Important APIs/Data Structures
- `struct fsr_info fsr_info[]` contents for classic 2-level MMU fault decoding.
- Entries tie fault classes to names, signal numbers/codes, and handler callbacks consumed by `fault.c`.

## Control Flow
- There is no control flow in this file itself; it is a static table consumed by abort dispatch in `fault.c`.
- The ordering and indices must match the decoded FSR values returned by `fsr_fs()`.

## Dependencies
- Depends on `struct fsr_info` and handler symbols declared in the ARM fault subsystem.
- Build selection pairs it with the non-LPAE / two-level descriptor format path.

## Integration Points
- `fault.c` indexes this table when dispatching data/instruction aborts.
- Complements `fault.h` bit decoding and the per-handler implementations in `fault.c`.

## Risks
- A wrong table slot silently routes one abort class to the wrong recovery or signal policy.
- Because the table is pure data, review has to validate semantic alignment manually.

## Test/Build Signals
- Build signals depend on whichever Kconfig path selects 2-level ARM fault decoding.
- Runtime symptoms are misreported abort reasons or incorrect handler selection for specific fault codes.
