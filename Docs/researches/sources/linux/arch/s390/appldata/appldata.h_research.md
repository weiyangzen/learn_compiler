# Research: sources/linux/arch/s390/appldata/appldata.h

## Purpose
This header defines the common appldata record and registration interface for the s390 z/VM monitor stream modules.

## Important APIs/Data Structures
The core data structure is `struct appldata_ops`, which carries list linkage, sysctl registration state, active status, record identity, callback, data buffer, record size, owning module, and two-byte EBCDIC modification level. The file also defines record IDs, sysctl IDs, size limits like `APPLDATA_MAX_REC_SIZE`, and declares `appldata_register_ops()`, `appldata_unregister_ops()`, and `appldata_diag()`.

## Control Flow
There is no executable control flow here; it defines the contract used by `appldata_base.c` and the record collectors. Collectors fill an `appldata_ops` instance and register it with the base layer.

## Dependencies
It depends on Linux list and sysctl types via included headers in the corresponding C files, plus the s390 appldata DIAG interface supplied by `<asm/appldata.h>`.

## Integration Points
This header is the narrow interface shared by the base appldata framework and the memory/OS/network collector modules in the listed sources.

## Risks
The record layout and IDs are part of a binary contract with z/VM consumers, so changing limits or `struct appldata_ops` use patterns incorrectly can break collection or ABI expectations. The size cap is particularly important because the base layer rejects oversized records.

## Test/Build Signals
The header’s constants and prototypes are consumed directly by the appldata modules; successful module compilation and registration are the practical signals.
