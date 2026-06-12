# Research: sources/linux/drivers/i2c/busses/i2c-pasemi-core.h

## Purpose
`i2c-pasemi-core.h` defines the shared state and exported interfaces for PA Semi PWRficient SMBus/I2C controller frontends.

## Important APIs/Data Structures
`struct pasemi_smbus` contains the parent device, `i2c_adapter`, mapped I/O base, clock divider, hardware revision, IRQ-use flag, and transfer completion. `PASEMI_HW_REV_PCI` is a sentinel for original PCI controllers that do not expose a hardware revision register. The header declares `pasemi_i2c_common_probe()` and `pasemi_irq_handler()`.

## Control Flow
Frontend drivers allocate and populate `struct pasemi_smbus`, including `dev`, `ioaddr`, `clk_div`, `hw_rev`, and any adapter class metadata. They then call `pasemi_i2c_common_probe()` to initialize the shared controller and register the adapter. Frontends that support interrupts request an IRQ using `pasemi_irq_handler()` and set `use_irq` accordingly.

## Dependencies
The header includes Linux atomic, clock, delay, device, I2C, SMBus, MMIO, kernel, and completion headers. It is intended for in-kernel PA Semi controller frontends and is not a standalone driver.

## Integration Points
The direct integration points are the PCI frontend in `i2c-pasemi-pci.c` and any platform-style frontend using the same core. The shared `i2c_adapter` is embedded in the state structure so common code can register it with parent-device linkage.

## Risks
The core assumes frontends correctly map controller registers and choose a valid clock divider before calling common probe. `use_irq` defaults are frontend-controlled, and mismatches between requested IRQs and the flag could cause waits to poll unexpectedly or wait for completions that never arrive. Changes to the structure layout affect all frontend users.

## Test/Build Signals
Build signals are successful compilation of `i2c-pasemi-core.c` and each frontend including this header. Runtime signals are indirect: common probe registering the adapter, transfer completion using either polling or IRQ completion, and frontend-specific probe paths filling the required fields correctly.
