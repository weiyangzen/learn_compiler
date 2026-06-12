# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_mp1.h

## Purpose
`ras_mp1.h` defines the generic MP1 RAS abstraction. It lets the rest of the RAS core query and dump MCA bank data without hardcoding MP1 message ids for each IP generation.

## Important APIs/Data Structures
`struct ras_mp1_ip_func` contains `get_valid_bank_count` and `dump_valid_bank`. `struct ras_mp1` stores IP version, versioned ops, and platform system callbacks. The header declares hardware init/fini and bank count/dump helpers.

## Control Flow
No direct flow exists in the header. Runtime flow is init-time ops selection followed by dispatch through `ras_mp1_get_bank_count()` or `ras_mp1_dump_bank()`.

## Dependencies
It includes `ras.h` and forward-declares `enum ras_err_type`. The implementation depends on versioned headers such as `ras_mp1_v13_0.h`.

## Integration Points
`ras_mp1.c` implements the generic API; `ras_mp1_v13_0.c` provides a concrete ops table; firmware EEPROM and ACA paths rely on MP1 system functions reachable through this abstraction.

## Risks
Because callbacks are required for hardware access, NULL system functions should be caught at init and not deferred to dump/query time. Future MP1 generations must implement both callbacks or callers need optional handling.

## Test/Build Signals
Build should check callback type compatibility. Tests can use fake `ras_mp1_ip_func` tables to verify dispatch, invalid type propagation, and NULL callback rejection in versioned code.
