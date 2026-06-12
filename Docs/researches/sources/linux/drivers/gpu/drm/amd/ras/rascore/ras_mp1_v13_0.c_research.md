# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_mp1_v13_0.c

## Purpose
`ras_mp1_v13_0.c` implements MP1 v13 RAS operations for MCA bank count and register dump. It translates generic RAS error types into MP1 message ids and calls platform MP1 system functions.

## Important APIs/Data Structures
The exported ops table is `mp1_ras_func_v13_0`. Internal message ids include query/dump commands for UE and CE/DE MCA banks. Limits are `MAX_UE_BANKS_PER_QUERY` and `MAX_CE_BANKS_PER_QUERY`.

## Control Flow
`mp1_v13_0_get_bank_count()` validates the output pointer and system callback, maps error type to a query message, calls `mp1_get_valid_bank_count`, rejects counts at or above the per-query maximum for UE/CE, and writes the count. `mp1_v13_0_dump_bank()` maps error type to a dump message and calls `mp1_dump_valid_bank`.

## Dependencies
It depends on `ras.h`, `ras_mp1.h`, `ras_core_status.h`, and `ras_mp1_v13_0.h`.

## Integration Points
Selected by `ras_mp1.c` for supported MP1 13.x versions. ACA collection code uses the generic MP1 APIs to discover and dump valid MCA banks.

## Risks
DE uses the CE query/dump path, but the count-limit check only names CE for the max check. Count values equal to the maximum are rejected, so firmware contracts must match this off-by-one interpretation.

## Test/Build Signals
Tests should cover UE, CE, DE, invalid error type, NULL count, missing callbacks, boundary counts 11/12, and dump message selection.
