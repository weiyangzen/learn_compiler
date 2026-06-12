# Research: sources/linux/drivers/bcma/driver_gmac_cmn.c

## Purpose

This file is the minimal initializer for the BCMA GBIT MAC COMMON core. Its only visible job in the listed source is to initialize the PHY mutex stored in the GMAC-common driver state.

## Important APIs/Data Structures

- `bcma_core_gmac_cmn_init(struct bcma_drv_gmac_cmn *gc)` is the only function.
- It operates on `struct bcma_drv_gmac_cmn`, specifically its `phy_mutex` member.

## Control Flow

- The function simply calls `mutex_init(&gc->phy_mutex)`.
- There is no conditional flow or teardown path in the listed source.

## Dependencies

- Depends on the GMAC-common state definition from the public BCMA headers and on kernel mutex primitives.

## Integration Points

- Called by higher-level BCMA initialization when a GMAC common core is present.
- Prepares synchronization for later PHY or MAC-common operations implemented elsewhere.

## Risks

- The file is tiny, but its mutex initialization is foundational; skipping it would leave later PHY accesses unsynchronized.
- Because the implementation is minimal, most interesting behavior must live in unlisted companion code.

## Test/Build Signals

- Build inclusion depends on `CONFIG_BCMA_DRIVER_GMAC_CMN`.
- Successful compilation and subsequent use of `phy_mutex` by downstream code are the practical signals.
