# Research: sources/linux/drivers/i2c/busses/i2c-hydra.c

## Purpose

`i2c-hydra.c` exposes the I2C lines in the Apple Hydra Mac I/O chip on PPC CHRP systems. It is a small PCI driver that bit-bangs SCL and SDA through Hydra `CachePD` register bits using the generic `i2c-algo-bit` implementation.

## Important APIs and Data Structures

- `hydra_bit_data` is a static `struct i2c_algo_bit_data` with GPIO-like callbacks, 5 microsecond delay, and one-second timeout.
- `hydra_adap` is a static `struct i2c_adapter` named `"Hydra i2c"`.
- `pdregw()` and `pdregr()` access the Hydra `CachePD` register.
- `hydra_bit_setscl()` and `hydra_bit_setsda()` implement open-drain behavior by clearing output-enable bits to release the line or asserting output-enable with low data to drive low.

## Control Flow

PCI probe reserves the `CachePD` register subregion, maps PCI BAR 0, clears SCL/SDA output enables, assigns the mapped Hydra pointer to the bit-algorithm data, sets the adapter parent, and registers the bus with `i2c_bit_add_bus()`. The bit algorithm then performs all I2C transfers by calling the line get/set callbacks. Remove clears output enables, unregisters the adapter, unmaps the BAR, and releases the memory region.

## Dependencies

Kconfig exposes `CONFIG_I2C_HYDRA`, dependent on `PCI` and `PPC_CHRP`, and selects `I2C_ALGOBIT`. The source depends on PCI IDs for Apple Hydra, `asm/hydra.h` for the register layout, MMIO helpers, and the Linux I2C bit-banging algorithm.

## Integration Points

It binds PCI vendor/device Apple Hydra through `hydra_ids` and registers a single global adapter. This adapter has no firmware node or dynamic private allocation; it is a legacy platform integration for CHRP hardware.

## Risks

The adapter and algorithm data are static singletons, so the design assumes at most one Hydra device. There is no devm management and no explicit PCI enable call in this file, consistent with old platform expectations but sensitive to PCI core changes. Bit-banged timing is fixed and not firmware-configurable. Hardware access is through a shared `CachePD` register, so unrelated users of the same register would need careful coordination outside this driver.

## Test and Build Signals

Build with `CONFIG_I2C_HYDRA` on a PPC CHRP configuration. Runtime signals are successful PCI match, memory-region reservation, adapter registration, idle-high SCL/SDA after probe and remove, and successful `i2cdetect` or simple client reads. Error tests should cover BAR map failure, memory-region conflict, and adapter registration failure cleanup.
