# Research: sources/linux/drivers/media/radio/radio-maxiradio.c

## Purpose
This PCI V4L2 radio driver supports the Guillemot Maxi Radio FM2000 using the shared TEA575x tuner framework.

## Important APIs/data structures
`struct maxiradio` contains `snd_tea575x`, V4L2 device, PCI device pointer, and base I/O port. `maxiradio_tea575x_set_pins`, `maxiradio_tea575x_get_pins`, and `maxiradio_tea575x_set_direction` implement `snd_tea575x_ops` for this board’s pin wiring. Probe/remove are registered through a PCI driver matching vendor/device IDs.

## Control flow
Probe allocates state, names/registers the V4L2 device, configures TEA575x ops and metadata, reserves PCI I/O region, enables the PCI device, stores the base port, and initializes the TEA575x core. Remove exits TEA575x, powers off the card by writing zero, unregisters V4L2, releases the region, and frees state.

## Dependencies
The driver depends on PCI, I/O port access, V4L2 device helpers, and `media/drv-intf/tea575x.h`. Kconfig selects `RADIO_TEA575X`.

## Integration points
The TEA575x helper supplies most V4L2 radio behavior. This file only maps abstract tuner pins to Maxi Radio I/O bits and handles PCI lifecycle.

## Risks
The data pin cannot be read, so `cannot_read_data` is set and search/readback behavior is limited. Probe does not explicitly call `pci_set_drvdata`; this relies on `snd_tea575x_init()` or related V4L2/TEA575x setup to make remove’s `pci_get_drvdata()` valid. The driver supports only the single listed PCI ID.

## Test/build signals
Build requires `CONFIG_RADIO_MAXIRADIO` and TEA575x support. Runtime signals include PCI ID match, reserved I/O BAR, successful `snd_tea575x_init()`, V4L2 radio node registration, and clean power-off on remove.
