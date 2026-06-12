# Research: sources/linux/drivers/input/gameport/emu10k1-gp.c

## Purpose

`emu10k1-gp.c` is a PCI gameport provider for Creative EMU10k1-family SoundBlaster Live and Audigy gameport functions. It registers a `struct gameport` backed by the PCI I/O resource so higher-level gameport joystick drivers can bind.

## Important APIs/Data Structures

- `struct emu` stores the `pci_dev`, allocated `gameport`, I/O base, and resource size.
- `emu_tbl` lists supported PCI device IDs `0x1102:0x7002` through `0x7005`.
- `emu_probe()` enables the PCI device, requests the I/O region, initializes the gameport name/phys/parent/io fields, and registers the port.
- `emu_remove()` unregisters the gameport, releases the I/O region, frees private state, and disables PCI.
- `emu_driver` is registered through `module_pci_driver()`.

## Control Flow

The PCI core matches a device from `emu_tbl` and calls `emu_probe()`. Probe allocates both wrapper state and a gameport, enables the PCI function, reads BAR 0 start and length, labels the port as `EMU10K1`, sets its physical path to `pci.../gameport0`, and reserves the I/O range with `request_region()`. After `pci_set_drvdata()`, `gameport_register_port()` hands the port to the generic gameport layer asynchronously.

On removal, the driver retrieves `struct emu`, calls `gameport_unregister_port()` to detach any child joystick driver, releases the requested region, frees state, and disables the PCI device.

## Dependencies

The file depends on PCI driver infrastructure, I/O port access support, `linux/gameport.h`, resource reservation, and the generic gameport core. It uses default gameport raw handlers supplied by `gameport.c` because it only sets `port->io`.

## Integration Points

This provider exposes the physical port consumed by protocol drivers such as analog or A3D joystick drivers. Its module alias table lets PCI hotplug/autoload find it. The `gameport` device parent is the PCI device, tying sysfs hierarchy and power/lifetime to PCI.

## Risks

Probe assumes BAR 0 is the correct I/O resource and that requesting the full BAR length is appropriate. Failure paths must free both the gameport and wrapper state without unregistering an unregistered port. Because no custom open/read callbacks are installed, correctness depends on default raw I/O handlers and platforms with usable I/O port access.

## Test/Build Signals

Build signals include `CONFIG_GAMEPORT_EMU10K1` producing `emu10k1-gp.o` or `emu10k1-gp.ko`. Runtime signals include PCI modalias matching, successful region reservation, a `gameport` device named `EMU10K1`, and higher-level gameport joystick drivers being able to open it in raw mode.
