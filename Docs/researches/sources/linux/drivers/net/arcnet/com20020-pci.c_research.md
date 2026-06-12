# Research: sources/linux/drivers/net/arcnet/com20020-pci.c

## Purpose
This driver supports PCI ARCnet cards using COM20020-compatible controllers, including Contemporary Controls, SOHARD, and EAE PLX-based variants with optional rotary IDs and software LEDs.

## Important APIs/Data Structures
- `struct com20020_pci_card_info` and channel/misc maps describe per-card BAR offsets, channel count, LED registers, rotary encoder offsets, and feature flags.
- `com20020pci_probe()` enables the PCI device, allocates per-card private state, creates one ARCnet netdevice per channel, validates COM20020 hardware, and registers devices through `com20020_found()`.
- `com20020pci_remove()` unregisters and frees all channel devices.
- LED class callbacks `led_tx_set()` and `led_recon_set()` write card-specific misc I/O registers.
- `com20020pci_id_table` maps PCI IDs to card-info records.

## Control Flow
Probe enables PCI, resolves card info, requests optional misc I/O space, then loops over each channel. For each channel it allocates an ARCnet device, requests channel I/O space, performs a dummy access after reset, assigns netdevice/COM20020 parameters, derives backplane/rotary settings, checks the hardware, and calls `com20020_found()`. If the card supports LEDs, it registers LED class devices and ARCnet LED triggers. Any channel failure triggers remove-style cleanup.

## Dependencies
The driver depends on PCI core APIs, I/O port resources, ARCnet core helpers, shared COM20020 code, LED class support, module parameters, and linked-list management.

## Integration Points
The PCI ID table drives module autoload. Devices created here use `com20020_netdev_ops` and common COM20020 setup, then interact with the ARCnet core through the same callback model as ISA devices. LED triggers connect ARCnet TX/reconfiguration events to hardware LEDs on supported cards.

## Risks
Multi-channel probe must clean up partially registered devices correctly. Card-specific BAR/offset tables are critical; an incorrect table can write the wrong I/O registers. Backplane and rotary handling contains vendor-specific overrides, so new cards need careful feature flag selection.

## Test/Build Signals
Build is controlled by `CONFIG_ARCNET_COM20020_PCI`. Runtime signals include PCI ID matching, I/O region request failures, empty-address or `com20020_check()` failures, per-channel netdevice creation, sysfs `backplane_mode`, and LED class device registration for LED-capable cards.
