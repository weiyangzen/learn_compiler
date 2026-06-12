# Research: sources/linux/drivers/soc/fsl/qbman/bman_priv.h

## Purpose
Provides private DPAA1 BMan declarations shared by BMan CCSR, portal, core API, and tests.

## Important APIs/Data Structures
Defines portal IRQ masks, BMan revision constants, `struct bm_portal_config`, external `bman_ip_rev`, external `bm_bpalloc`, portal creation/API prototypes, cleanup-state helpers, and `bm_shutdown_pool()`.

## Control Flow
No runtime flow. It establishes internal contracts among the BMan source files.

## Dependencies
Includes `dpaa_sys.h` and public `soc/fsl/bman.h` for buffer and system helper types.

## Integration Points
`bman.c`, `bman_ccsr.c`, `bman_portal.c`, and BMan tests include this header to share revision state, portal config shape, and internal functions.

## Risks
The header intentionally exposes internals across compilation units. Changing masks or config fields can break portal IRQ setup and runtime pool APIs.

## Test/Build Signals
Successful compilation of all BMan objects validates declaration consistency. Runtime portal and pool tests validate the contracts.
