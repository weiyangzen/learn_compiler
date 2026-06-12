# Research: sources/linux/drivers/gpu/drm/xe/xe_i2c.c

## Purpose
`xe_i2c.c` discovers and exposes an MMIO-backed Synopsys DesignWare I2C controller embedded in Xe hardware, then creates an I2C client for the attached Add-In Management Controller. It also bridges Xe top-level interrupts, power-management state, and regmap accesses to the platform I2C controller driver.

## Important APIs/Data Structures
The public APIs are `xe_i2c_probe()`, `xe_i2c_present()`, `xe_i2c_irq_handler()`, `xe_i2c_irq_reset()`, `xe_i2c_irq_postinstall()`, `xe_i2c_pm_suspend()`, and `xe_i2c_pm_resume()`. Internal state is `struct xe_i2c` from `xe_i2c.h`, especially the endpoint descriptor, platform device, adapter pointer, notifier, IRQ domain, and MMIO pointer.

Important helpers include `xe_i2c_read_endpoint()` for SG remap endpoint discovery, `xe_i2c_register_adapter()` for platform-device creation, `xe_i2c_notifier()` for detecting the child I2C adapter, and `xe_i2c_create_irq()` for creating a one-entry IRQ domain when endpoint capabilities advertise IRQ support.

## Control Flow
`xe_i2c_probe()` checks `xe->info.has_i2c`, skips SR-IOV VFs, reads the endpoint cookie, allocates `struct xe_i2c`, resumes the controller to D0, creates a regmap over the I2C MMIO window, registers an I2C bus notifier, creates an optional IRQ mapping, registers the DesignWare platform device, enables I2C IRQ delivery, and installs a managed cleanup action. When the I2C adapter appears under the platform device, the notifier stores it and schedules work that creates the `"amc"` client at the endpoint-provided address.

The IRQ path checks the `I2C_IRQ` bit in the Xe master interrupt register, forwards the interrupt to the mapped adapter IRQ, then toggles `PCI_COMMAND_INTX_DISABLE` to deassert and reassert the bridge interrupt. PM suspend/resume writes PCI PMCSR state and re-enables memory/master bits after D3cold.

## Dependencies
The file depends on Linux platform devices, fwnode software nodes, I2C core, IRQ domains, regmap, PCI constants, and workqueues. Xe dependencies include root tile MMIO access, I2C and IRQ register definitions, SR-IOV checks, and survivability mode gating.

## Integration Points
`xe_irq.c` calls the reset, postinstall, and IRQ handler functions as part of global IRQ setup and dispatch. Runtime PM code calls suspend/resume helpers. The Linux DesignWare I2C platform driver binds to the synthetic `i2c_designware` device using the provided software-node properties and regmap callbacks.

## Risks
Endpoint layout is read as two 32-bit MMIO registers into a packed descriptor, so cookie and address interpretation must match firmware. The bus notifier can run during platform-device registration, which is why the code avoids `platform_device_register_full()`. IRQ support is disabled in survivability boot mode. Cleanup must unregister client devices, notifier, platform device, fwnode, and IRQ domain in a safe order.

## Test/Build Signals
Build coverage requires `CONFIG_I2C` for the real implementation. Runtime signals include a valid endpoint cookie `0xde`, successful platform-device registration, creation of an `"amc"` I2C client, and working forwarded IRQs when `XE_I2C_EP_CAP_IRQ` is present.
