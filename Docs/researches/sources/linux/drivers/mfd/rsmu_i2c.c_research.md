# Research: sources/linux/drivers/mfd/rsmu_i2c.c

## Purpose
This file is the I2C frontend for Renesas/IDT SMU devices. It builds the correct regmap for ClockMatrix, Sabre, or SnowLotus parts, including custom paged access for ClockMatrix, then delegates child registration to `rsmu_core_init()`.

## Important APIs/Data Structures
`rsmu_i2c_probe()` is the main entry point. Custom I2C accessors include `rsmu_i2c_read_device()`, `rsmu_i2c_write_device()`, SMBus equivalents, `rsmu_write_page_register()`, and regmap callbacks `rsmu_i2c_reg_read()`/`rsmu_i2c_reg_write()`. Regmap configs are provided for native I2C ClockMatrix, SMBus ClockMatrix, Sabre range-mapped paging, and SnowLotus 16-bit big-endian addressing.

## Control Flow
Probe allocates `struct rsmu_ddata`, stores it as client data, chooses the device type from the I2C ID table, selects a regmap config, initializes the regmap, and calls `rsmu_core_init()`. ClockMatrix selects native I2C transfer callbacks if available, otherwise SMBus block callbacks. Remove calls `rsmu_core_exit()`.

## Dependencies
The driver depends on I2C/SMBus adapter capabilities, regmap, MFD core, and the shared RSMU core. ClockMatrix paging depends on `RSMU_CM_SCSR_BASE`, `RSMU_CM_PAGE_ADDR`, and the cached `rsmu->page` value.

## Integration Points
I2C IDs and OF compatibles cover `8a34000`, `8a34001`, `82p33810`, `82p33811`, `8v19n850`, and `8v19n851`. Once the regmap is initialized, child devices are the same as those created by `rsmu_core.c`.

## Risks
The page cache in `rsmu->page` is shared state; callers need the higher-level lock when sequences must be atomic. `rsmu_i2c_write_device()` does not verify that `i2c_master_send()` wrote all bytes, only negative errors. ClockMatrix regmap cache is disabled, so bus errors directly affect all accesses.

## Test/Build Signals
Build coverage includes both I2C and RSMU core. Runtime signals include selecting the native I2C versus SMBus path based on adapter functionality, successful page-register writes for SCSR addresses, and PHC/cdev child registration.
