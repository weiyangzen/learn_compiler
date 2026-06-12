# Research: sources/linux/drivers/reset/spacemit/reset-spacemit-k1.c

## Purpose
Defines SpacemiT K1 reset descriptor tables and auxiliary-driver IDs for K1 CCU reset domains.

## Important APIs/Data Structures
The file builds `struct ccu_reset_data` arrays for MPMU, APBC, APMU, RCPU, RCPU2, and APBC2 domains. Each array is wrapped in `struct ccu_reset_controller_data`. `K1_AUX_DEV_ID()` creates auxiliary IDs with driver data.

## Control Flow
There is no custom reset logic; the auxiliary driver uses `spacemit_reset_probe()` from the common implementation. When a matching CCU auxiliary device appears, its driver data selects the relevant reset table.

## Dependencies
Depends on SpacemiT K1 syscon register definitions, K1 reset/clock binding IDs, the common SpacemiT reset header, module support, and auxiliary bus through the common code.

## Integration Points
Auxiliary device names include `spacemit_ccu.k1-mpmu-reset`, `k1-apbc-reset`, `k1-apmu-reset`, `k1-rcpu-reset`, `k1-rcpu2-reset`, and `k1-apbc2-reset`. The driver imports namespace `RESET_SPACEMIT`.

## Risks
Large sparse reset arrays must stay aligned with binding IDs. Some descriptors use only assert or only deassert masks, so incorrect masks can make one transition ineffective.

## Test/Build Signals
Build requires K1 CCU headers and namespace import. Runtime validation should instantiate each auxiliary reset domain and verify representative APBC, APMU, and RCPU resets.
