# Research: sources/linux/drivers/bcma/driver_chipcommon_b.c

## Purpose

This file implements support for the ChipCommon B unit, specifically the MII management window used on some BCMA systems. It is a small helper driver that maps the secondary register block and provides serialized writes through the MII management interface.

## Important APIs/Data Structures

- `bcma_chipco_b_mii_write()` writes an offset/value pair through the mapped MII management registers.
- `bcma_core_chipcommon_b_init()` maps the secondary address space and marks setup complete.
- `bcma_core_chipcommon_b_free()` unmaps the region.
- Internal helper `bcma_wait_reg()` polls a memory-mapped register until a masked value is observed or a timeout occurs.

## Control Flow

- Initialization is idempotent: if `setup_done` is already set, `bcma_core_chipcommon_b_init()` returns immediately.
- Otherwise it ioremaps `core->addr_s[1]` for one BCMA core-sized window and stores the pointer in `ccb->mii`.
- `bcma_chipco_b_mii_write()` writes the target offset into `BCMA_CCB_MII_MNG_CTL`, waits for the controller to become idle, writes the value into the command/data register, and waits again for completion.
- Teardown simply `iounmap()`s the region if present.

## Dependencies

- Uses BCMA register definitions, `ioremap/iounmap`, and subsystem logging.
- Depends on `struct bcma_drv_cc_b` layout from public BCMA headers.

## Integration Points

- Called from higher-level BCMA initialization when a ChipCommon B core exists.
- Provides a specialized programming path that other BCMA networking/PHY-related code can use.

## Risks

- Busy-wait timeout handling is the main hardware risk; failure means register transactions may silently not reach the device.
- Mapping `addr_s[1]` assumes the secondary address window layout is correct for the target core.

## Test/Build Signals

- Exported `bcma_chipco_b_mii_write()` signals wider subsystem use.
- Runtime logging on timeout is the main diagnostic signal for failures.
