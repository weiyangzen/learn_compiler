# Research: sources/linux/arch/mips/pci/pci-rt2880.c

## Purpose
This file implements PCI host support for Ralink RT288x SoCs. It provides config-space read/write hooks, sets up the controller’s memory and I/O windows, assigns IRQs for root-bus devices, and registers a DT-driven platform driver.

## Important APIs/data structures
- `rt2880_pci_config_read()` / `rt2880_pci_config_write()`: raw config-space accessors using controller address/data registers.
- `rt2880_pci_get_cfgaddr()`: helper that builds the controller-specific config-cycle address.
- `struct pci_ops rt2880_pci_ops` and `struct pci_controller rt2880_pci_controller`.
- `rt288x_pci_probe()`: host initialization and registration path.
- `pcibios_map_irq()` and `pcibios_plat_dev_init()`: platform hooks for IRQ selection and slot 0 enablement.

## Control flow
During probe, the driver remaps the PCI controller block and PCI I/O window, sets `io_map_base` and the global I/O port base, narrows `ioport_resource`, clears/reset controller config, programs arbiter, BAR, memory, I/O, ID, class, and interrupt-mask registers, seeds BAR0 for slot 0, records the OF node, and registers the controller. Config-space operations build a bus/slot/function/register address, write it to the config-address register, and then read/modify/write the config-data register based on transfer size. `pcibios_map_irq()` only routes bus 0 slot `0x11` to the PCI CPU IRQ, BUGing on unknown slots. `pcibios_plat_dev_init()` contains a one-time slot-0 initialization workaround that enables BAR0 and the command bits for the root-bus device.

## Dependencies
- Ralink RT288x register definitions and platform-driver/OF infrastructure.
- Generic MIPS PCI registration.
- Linux I/O mapping and PCI hooks.

## Integration points
- Uses DT compatible `"ralink,rt288x-pci"` for probe.
- The controller participates in the common PCI scan path through `register_pci_controller()`.
- The Ralink IRQ number must match the platform interrupt controller setup.

## Risks
- IRQ mapping is extremely rigid and will BUG on unexpected slot layouts.
- Probe does not validate `ioremap()` results for the controller or I/O base before dereferencing them.
- One-time slot 0 setup in `pcibios_plat_dev_init()` is a workaround that assumes enumeration order eventually touches another root-bus device.
- Several controller programming values are fixed magic constants with minimal explanation.

## Test/build signals
- Successful probe should produce a registered PCI root bus with I/O base set via `set_io_port_base()`.
- Unknown slot IRQ mapping triggers a loud error and `BUG()`, making slot layout validation important.
- Slot 0 device functionality after enumeration is a key runtime signal because it depends on the late initialization workaround.
