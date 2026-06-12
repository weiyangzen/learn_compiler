# Research: sources/linux/drivers/net/phy/open_alliance_helpers.h

## Purpose
`open_alliance_helpers.h` defines the shared field masks, constants, and function prototypes for OPEN Alliance 1000BASE-T1 TDR diagnostic helpers.

## Important APIs/data structures
The header defines activation states, status codes, and distance encoding for an `OA_1000BT1_HDD_TDR`-style register. Public APIs are `oa_1000bt1_get_ethtool_cable_result_code()` and `oa_1000bt1_get_tdr_distance()`.

## Control flow
There is no runtime control flow in this header. It provides constants used by helper implementation and by drivers that need to program or interpret TDR activation, status, and distance fields.

## Dependencies
The header assumes bit helper macros such as `GENMASK()` are available through the including context. It is paired with `open_alliance_helpers.c` and intended for Linux PHY drivers.

## Integration points
Drivers include this header to access standard OPEN Alliance TDR masks and helper declarations. The header decouples device-specific register offsets from common bit meanings: each driver supplies the register value while these constants describe how to interpret it.

## Risks
Because no Linux header is included here for `GENMASK()` or `u16`, including it from a context that has not already included the relevant kernel types/bitops headers can fail. The distance comments describe approximate meter buckets, while the implementation returns centimeters by multiplying by 100; callers must present units consistently.

## Test/build signals
Build signals include successful compilation of both the helper implementation and any driver including the header. Functional signals are correct extraction of activation, status, and distance fields when used against OPEN Alliance-compliant 1000BASE-T1 diagnostic registers.
