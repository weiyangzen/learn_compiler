# Research: sources/linux/drivers/usb/host/fhci-hub.c

## Purpose
`fhci-hub.c` implements FHCI's one-port virtual root hub and the board-facing transceiver control needed to expose FHCI as a USB host port. It translates USB hub-class requests into FHCI root-hub state changes, controls optional power/speed GPIOs, drives reset signaling through GPIO/QE pin switching, and reports root-hub change bits to the USB core.

## Important APIs/Data Structures
- `root_hub_des[]` is the fixed hub descriptor for a single downstream port with individual port power switching and no overcurrent protection.
- `fhci_config_transceiver()` sets board transceiver state for power-off, disabled/waiting, low-speed, and full-speed modes through optional `GPIO_POWER` and `GPIO_SPEED`.
- `fhci_port_disable()`, `fhci_port_enable()`, `fhci_io_port_generate_reset()`, and `fhci_port_reset()` implement port state transitions and bus reset.
- `fhci_hub_status_data()` returns a one-byte bitmap when root-port change bits are pending.
- `fhci_hub_control()` handles standard hub requests such as `GetHubDescriptor`, `GetPortStatus`, `SetPortFeature`, and `ClearPortFeature`.
- The backing state is `struct virtual_root_hub`, especially `hub`, `port`, and `feature` fields stored in `fhci->vroot_hub`.

## Control Flow
Port power and speed are abstracted through `fhci_gpio_set_value()`, which ignores absent optional GPIOs and delays briefly after setting present GPIOs. A port reset stops SOF generation, temporarily disables the controller, masks IDLE interrupts, drives reset through GPIO outputs, restores QE-dedicated pin control, re-enables the controller, and restarts SOF timing.

`fhci_hub_status_data()` runs under `fhci->lock` and reports bit 1 when any connection, enable, suspend, reset, or overcurrent change bit is present. `fhci_hub_control()` also runs under the lock and mutates virtual hub state according to hub-class feature selectors. Setting power turns on transceiver waiting mode; setting reset performs a port reset, sets enable, and clears reset status. Clearing enable disables the FHCI port and updates change bits. Descriptor and status requests copy the current virtual hub state into USB little-endian response structures.

## Dependencies
This file uses Linux USB hub request constants, `struct usb_hcd` root-hub callback contracts, GPIO descriptor APIs, QE pin helpers via `fhci_io_port_generate_reset()`, register accessors for the FHCI mode/mask registers, and scheduler cleanup through `fhci_flush_all_transmissions()`. It relies on `fhci.h` for root-hub state, port-status enums, GPIO/pin indexes, and helper prototypes.

## Integration Points
- Registered through `fhci_driver.hub_status_data` and `fhci_driver.hub_control` in `fhci-hcd.c`.
- Called by FHCI lifecycle paths to power down the transceiver during USB free/disable.
- Coordinates with `fhci-sched.c` device connect/disconnect handlers via shared `usb->port_status`, saved interrupt mask, SOF timer, and virtual root-hub change flags.
- Board integration is through GPIO descriptors populated by `of_fhci_probe()`.

## Risks
- `fhci_hub_control()` calls helpers that disable/enable interrupts and manipulate hardware while the HCD lock is held; any future helper that sleeps would be unsafe in this context.
- Port feature clearing uses bit and status manipulation directly; incorrect change-bit handling can make the USB hub core miss or repeatedly process events.
- Reset signaling depends on exact GPIO direction changes and QE pin dedication order, which is board- and SoC-specific.
- Optional GPIO absence is tolerated for power/speed, but required reset-related GPIOs are assumed present by reset generation.

## Test/Build Signals
This file is included in `fhci-y` and therefore builds with `CONFIG_USB_FHCI_HCD`. Runtime signals include correct root hub descriptor reporting one port, hub status-change notifications on connect/disconnect/reset, successful port power/reset handling during enumeration, and no stuck change bits after hub-core `ClearPortFeature` requests.
