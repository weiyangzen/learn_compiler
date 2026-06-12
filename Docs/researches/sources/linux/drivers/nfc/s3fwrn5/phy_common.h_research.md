# Research: sources/linux/drivers/nfc/s3fwrn5/phy_common.h

## Purpose

This header defines the shared physical-layer state used by S3FWRN5 bus transports and declares the common GPIO power helpers.

## Important APIs/Data Structures

- `S3FWRN5_EN_WAIT_TIME` defines the millisecond wait used after enable/wake transitions.
- `struct phy_common` holds the NCI device pointer, mode, mutex, enable GPIO, and firmware-wake GPIO.
- `s3fwrn5_phy_set_wake`, `s3fwrn5_phy_set_mode`, and `s3fwrn5_phy_get_mode` are exported helper declarations.
- The implementation also exports `s3fwrn5_phy_power_ctrl`, though this header does not declare it directly.

## Control Flow

The header has no runtime control flow. It establishes the common state shape used by I2C and UART transports before they call the shared core.

## Dependencies

It includes GPIO consumer APIs and `s3fwrn5.h` for mode and NCI device definitions. Users must also include locking support through normal kernel headers.

## Integration Points

`i2c.c` embeds `struct phy_common` in `struct s3fwrn5_i2c_phy`; `uart.c` embeds it in `struct s3fwrn82_uart_phy`. Both pass the enclosing object as `phy_id` to the shared S3FWRN5 core and use common helpers in their PHY ops.

## Risks

Because `phy_common` is embedded as the first member in both transport structs, helpers that cast `void *phy_id` to `struct phy_common *` rely on that layout. Reordering the embedded member would break common helper casts. The missing prototype for `s3fwrn5_phy_power_ctrl` can hide interface drift if call sites are not compiled with strict prototypes.

## Test/Build Signals

Build signals include both transports compiling against the structure and helper declarations. Runtime signals include correct GPIO acquisition, mode reads matching mode writes, and successful wake/power behavior across both I2C and UART transports.
