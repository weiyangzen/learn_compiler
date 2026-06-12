# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_i2c.c

## Purpose
- Implements a GPIO-backed bit-banged I2C adapter used for hibmc VDAC/DDC EDID reads.
- Maps SCL/SDA line operations onto hibmc GPIO data and direction MMIO registers.

## Important APIs/Data Structures
- GPIO registers are `GPIO_DATA` and `GPIO_DATA_DIRECTION`; masks are `I2C_SCL_MASK` and `I2C_SDA_MASK`.
- Low-level helpers `hibmc_set_i2c_signal()` and `hibmc_get_i2c_signal()` manipulate one GPIO line.
- I2C algorithm callbacks are `hibmc_ddc_setsda()`, `hibmc_ddc_setscl()`, `hibmc_ddc_getsda()`, and `hibmc_ddc_getscl()`.
- Public APIs `hibmc_ddc_create()` and `hibmc_ddc_del()` register and unregister the I2C adapter.

## Control Flow
- Creating DDC initializes adapter metadata, parent device, adapter data, bit-bang timing, callback pointers, and registers the bus with `i2c_bit_add_bus()`.
- Driving a high value releases the line by clearing the direction bit; driving low writes the data bit low and then makes the GPIO an output.
- Reading a line first ensures the direction bit is cleared so the line is sampled as input, then returns the GPIO data bit.
- Deletion unregisters the adapter with `i2c_del_adapter()`.

## Dependencies
- Depends on Linux I2C bit-bang support, PCI/device context, DRM probe helper users, and MMIO access to hibmc GPIO registers.
- Uses `struct hibmc_vdac` and `to_hibmc_drm_private()` from the hibmc driver header.

## Integration Points
- Called by `hibmc_vdac_init()` before VGA connector initialization and by the connector destroy/error paths for cleanup.
- The adapter is passed to `drm_connector_init_with_ddc()` and `drm_edid_read_ddc()`.

## Risks
- Direction-bit semantics are hardware-specific; reversing input/output behavior would break DDC.
- The adapter uses fixed `udelay` and timeout values, so marginal monitors or long cables can expose timing issues.
- GPIO lines are shared MMIO state, so concurrent access outside the I2C adapter would corrupt DDC transactions.

## Test/Build Signals
- Build verifies I2C bit algorithm and DRM connector users agree on adapter types.
- Runtime validation is successful EDID reads on VGA, fallback to no-EDID modes when absent, and clean adapter removal.
