# Research: sources/linux/drivers/input/gameport/fm801-gp.c

## Purpose

`fm801-gp.c` provides gameport support for the ForteMedia FM801 PCI audio controller. It exposes the controller's joystick I/O block as a Linux `gameport`, with both raw and cooked read support.

## Important APIs/Data Structures

- `struct fm801_gp` stores the registered gameport and reserved resource.
- `fm801_gp_cooked_read()` reads axis and button state from FM801 registers at offsets `+2`, `+4`, `+6`, and `+8`.
- `fm801_gp_open()` accepts `GAMEPORT_MODE_RAW` and, when cooked support is compiled in, `GAMEPORT_MODE_COOKED`.
- `fm801_gp_probe()` enables PCI, configures the gameport, reserves a 0x10-byte I/O region, enables joystick channels, and registers the port.
- `fm801_gp_driver` is registered through `module_pci_driver()`.

## Control Flow

PCI matching calls `fm801_gp_probe()`. Probe allocates wrapper state and a `gameport`, enables the PCI function, sets callbacks and metadata, uses BAR 0 as `port->io`, and reserves the I/O range. It then writes `0x60` to `port->io + 0x0d` to enable joystick channels before calling `gameport_register_port()`.

Consumers open the port through the gameport core. In cooked mode, `fm801_gp_cooked_read()` samples hardware registers, decodes two-bit button fields, converts 13-bit axis readings into scaled values, treats `0xffff` as absent axes, and resets conversion by writing `0xff` to the base port. Removal unregisters the gameport, releases the resource, frees state, and disables the PCI device.

## Dependencies

The driver depends on PCI, I/O port access (`HAS_IOPORT` in Kconfig), resource management, and the generic gameport subsystem. It uses `inw`, `outw`, and `outb` for direct hardware access.

## Integration Points

The registered gameport can be consumed by gameport joystick protocol drivers. Cooked mode allows clients that understand generic axes/buttons to avoid doing timing-based raw reads. PCI modalias data enables automatic module loading for `PCI_VENDOR_ID_FORTEMEDIA` and `PCI_DEVICE_ID_FM801_GP`.

## Risks

Direct I/O register assumptions are hardware-specific; incorrect offsets or enable writes could disturb adjacent audio-controller functions. The resource is released with `release_resource()` and then wrapper memory is freed, so ownership must remain clear. Cooked reads reset the hardware each call, which may interact poorly with simultaneous raw users if locking were bypassed.

## Test/Build Signals

Build signals include `CONFIG_GAMEPORT_FM801` compiling the module only when PCI and I/O ports are available. Runtime signals include successful PCI probe, reservation of the 0x10-byte joystick region, a registered gameport named `FM801`, cooked reads returning axes/buttons, and clean unregister on module removal.
