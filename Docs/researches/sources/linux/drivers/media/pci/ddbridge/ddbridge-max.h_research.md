# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-max.h

## Purpose
This header exposes MAX-card support entry points to the DDBridge core.

## Important APIs/Data Structures
It declares `ddb_lnb_init_fmode`, `ddb_fe_attach_mxl5xx`, and `ddb_fe_attach_mci`. All use DDBridge core structures such as `struct ddb`, `struct ddb_link`, and `struct ddb_input`.

## Control Flow
There is no executable control flow. The declarations allow core code and sysfs helpers to call MAX support routines implemented in `ddbridge-max.c`.

## Dependencies
It includes `ddbridge.h` for shared DDBridge types and constants.

## Integration Points
`ddbridge-core.c` includes this header for frontend attach and fmode sysfs store paths. `ddbridge-max.c` implements the functions.

## Risks
The interface is small; risk is limited to signature drift or missing build linkage when MAX-specific objects are disabled while core still references them.

## Test/Build Signals
Compilation of core and MAX support verifies declarations. Runtime validation is through MAX/MCI frontend attach and fmode changes.
