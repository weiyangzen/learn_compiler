# Research: sources/linux/drivers/i2c/busses/i2c-pxa-pci.c

## Purpose

This file is PCI glue for Intel CE4100 I2C controllers. The PCI function exposes three BARs, each representing a PXA-like I2C controller; this driver creates three platform devices named `ce4100-i2c` so the main PXA I2C driver can handle them.

## Important APIs and Data Structures

`struct ce4100_devices` stores the three child `platform_device` pointers. `add_i2c_device()` builds one child device from a PCI BAR, an IRQ resource, matched OF child node, and `struct i2c_pxa_platform_data`.

The PCI ID table matches Intel vendor ID and device `0x2e68`. The driver is registered with `builtin_pci_driver()`, so it is built in rather than a normal unloadable module path.

## Control Flow

Probe enables the PCI device with managed PCI enablement and requires a parent OF node. It allocates `ce4100_devices`, then iterates BARs 0 through 2. For each BAR, `add_i2c_device()` creates memory and IRQ resources, searches child OF nodes for a resource matching that BAR, reads optional `fast-mode`, allocates a platform device, attaches resources and platform data, sets the OF node and parent, and adds the device.

If any child creation fails, probe unregisters previously added platform devices and frees the container. There is no remove callback in this built-in driver.

## Dependencies

This glue depends on PCI, platform-device creation APIs, OF address translation, and `linux/platform_data/i2c-pxa.h`. Runtime I2C behavior depends entirely on `i2c-pxa.c` binding to the generated `ce4100-i2c` platform devices.

## Integration Points

The integration boundary is the platform device named `ce4100-i2c`, which matches the PXA driver's platform ID table. Each child gets one MEM resource from a PCI BAR and one IRQ resource from the PCI device IRQ. The OF child node is matched by exact translated address range and receives `fast-mode` as PXA platform data.

## Risks

The OF child matching is strict on start, end, and flags; mismatched firmware descriptions prevent child creation. A single shared PCI IRQ is assigned to all three platform devices. The static `devnum` increments globally and is not rolled back after failed probes, which is acceptable for built-in/simple enumeration but is not a reusable hotplug design. Without a remove callback, this assumes the PCI device is not dynamically removed.

## Test and Build Signals

Build should compile with PCI, OF address helpers, platform-device APIs, and the PXA platform-data header. Runtime validation is successful creation of three `ce4100-i2c` children, matching child OF nodes for all three BARs, correct propagation of `fast-mode`, and subsequent binding by the PXA I2C adapter driver.
