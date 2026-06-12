# Research: sources/linux/drivers/i2c/busses/i2c-pca-platform.c

## Purpose

This file is the platform-device driver for memory-mapped PCA9564/PCA9665 I2C controllers. It maps platform resources and reset GPIOs into the `i2c-algo-pca` callback model and supports both device-tree and legacy platform data.

## Important APIs and Data Structures

`struct i2c_pca_pf_data` owns the mapped register base, optional IRQ, optional reset GPIO, wait queue, `struct i2c_adapter`, and `struct i2c_algo_pca_data`. Separate read/write callbacks handle 8-bit, 16-bit, and 32-bit register spacing by multiplying the PCA register index by 1, 2, or 4.

The algorithm callbacks are `i2c_pca_pf_waitforcompletion()`, `i2c_pca_pf_resetchip()` or `i2c_pca_pf_dummyreset()`, and the selected register read/write functions. Adapter registration uses `i2c_pca_add_numbered_bus()`.

## Control Flow

Probe gets an optional IRQ and treats absence as polling mode. It allocates driver data, maps memory resource 0, initializes the wait queue and adapter metadata, obtains an optional active-low reset GPIO, and reads `clock-frequency` with a 59 kHz default. Legacy platform data can override timeout and clock speed.

The resource flags select register alignment. If an IRQ exists, probe requests it with a falling-edge trigger. The interrupt handler verifies `I2C_PCA_CON_SI` before waking the wait queue. Finally probe registers the numbered adapter and saves driver data.

Remove only calls `i2c_del_adapter()`; mapped memory, IRQ, GPIO, and allocation are devm-managed.

## Dependencies

The driver depends on the platform bus, MMIO resource metadata, Linux GPIO descriptors, IRQs, device properties/OF, optional `struct i2c_pca9564_pf_platform_data`, and `i2c-algo-pca`.

## Integration Points

Device-tree compatibles are `nxp,pca9564` and `nxp,pca9665`. The adapter inherits the platform device OF node for child-device enumeration. Platform data remains supported for non-DT users. The reset line is consumed as the optional `"reset"` GPIO.

## Risks

The driver relies on `resource->flags & IORESOURCE_MEM_TYPE_MASK` to infer register spacing; wrong resource flags will address the controller incorrectly. If no reset GPIO is present, the dummy reset callback warns that the chip can remain stuck. IRQ-less polling works but depends on the timeout and 100 microsecond poll loop. Platform data overrides property-derived clock settings, which can surprise mixed configurations.

## Test and Build Signals

Build should include `i2c-algo-pca`, GPIO descriptor APIs, and OF/platform property support. Runtime signals are successful memory mapping, optional IRQ registration, `i2c_pca_add_numbered_bus()` success, and functional transfers in both interrupt and polling modes. Device-tree tests should vary memory resource width flags and reset GPIO presence.
