# Research: sources/linux/security/apparmor/include/signal.h

## Purpose
This header defines small shared constants for AppArmor signal mediation, separating signal table sizing from the broader IPC declarations.

## Important APIs/data structures
`SIGUNKNOWN` is the internal ID for unmapped signals. `MAXMAPPED_SIG` is the size of the architecture signal mapping table. `MAXMAPPED_SIGNAME` includes the extra existence-test name. `SIGRT_BASE` is the base internal ID used for real-time signal names.

## Control flow
There is no executable control flow. These constants are consumed by signal mapping and auditing code to keep array sizes and real-time signal formatting consistent.

## Dependencies
The header has no includes and only provides preprocessor constants.

## Integration points
`sig_names.h` uses these constants to size `sig_map` and `sig_names`. `ipc.c` uses them to map Linux signal numbers and to decide whether to print a symbolic name, `unknown`, or `rtmin+N`.

## Risks
Changing these constants without updating the tables in `sig_names.h` or policy expectations can create out-of-bounds indexes or incompatible signal IDs. `ipc.h` duplicates two constants, so drift is possible.

## Test/build signals
Build signals include array-size consistency in `sig_names.h`. Runtime signals include correct real-time and unknown signal audit formatting.
