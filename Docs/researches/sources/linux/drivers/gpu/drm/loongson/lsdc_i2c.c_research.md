# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_i2c.c

## Purpose
Implements GPIO-bitbanged I2C adapters for Loongson display-controller DDC channels using DC GPIO data and direction registers.

## Important APIs/Data Structures
Key API is `lsdc_create_i2c_chan()`. Static helpers implement `i2c_algo_bit_data` callbacks for setting and reading SDA/SCL by manipulating `LS7A_DC_GPIO_DIR_REG` and `LS7A_DC_GPIO_DAT_REG`.

## Control Flow
Creation allocates `struct lsdc_i2c`, assigns pin masks for pipe 0 or pipe 1, points it at MMIO GPIO registers, fills bit-bang callbacks/timing, initializes an unnamed-number I2C adapter, registers it with `i2c_bit_add_bus()`, and registers managed cleanup. Set/get helpers lock `ldev->reglock`, configure open-drain-like input/output behavior, and read/write GPIO bits.

## Dependencies
Depends on DRM managed logging, I2C core, I2C algobit, central Loongson state, and GPIO register definitions.

## Integration Points
Called during `lsdc_modeset_init()` before output initialization so connectors can use the adapter as DDC.

## Risks
If an invalid index is passed after allocation, the function returns without freeing `li2c`. GPIO register access is shared and protected with `reglock`, but other register users do not necessarily use that lock. Timing is fixed at 5 us and 2200 us timeout.

## Test/Build Signals
Build signal is linkage with I2C algobit. Runtime signals include `lsdc-i2c0` and `lsdc-i2c1` adapter creation logs and successful EDID/DDC probing.
