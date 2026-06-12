# Research: sources/linux/drivers/usb/typec/mux/intel_pmc_mux.c

## Purpose
`intel_pmc_mux.c` controls USB Type-C muxing and USB role switching through Intel PMC firmware. It sends PMC USBC IPC commands for connect, disconnect, safe mode, DisplayPort, Thunderbolt, USB4, and HPD operations, while reading IOM port status for current routing state.

## Important APIs/Data Structures
- `struct pmc_usb` owns the platform device state, Intel SCU IPC device, per-port array, IOM ACPI device, mapped IOM status memory, and debugfs root.
- `struct pmc_usb_port` stores per-port Type-C switch/mux devices, USB role switch, USB2/USB3 port numbers, orientation, role, optional SBU/HSL orientation overrides, and cached IOM status.
- `struct altmode_req` is the packed PMC alternate-mode command payload.
- Core helpers are `pmc_usb_command()`, `pmc_usb_connect()`, `pmc_usb_disconnect()`, `pmc_usb_mux_safe_state()`, `pmc_usb_mux_dp()`, `pmc_usb_mux_tbt()`, and `pmc_usb_mux_usb4()`.

## Control Flow
- Module init creates `debugfs/usb/intel_pmc_mux` and registers a platform driver.
- Probe counts child connector nodes, acquires Intel SCU IPC, locates an IOM ACPI device by HID, maps IOM status MMIO, creates debugfs, and registers per-port Type-C switch, mode mux, and USB role switch based on child properties.
- Orientation callback caches orientation after refreshing IOM status.
- USB role callback sends disconnect for `USB_ROLE_NONE` or connect for host/device and updates cached role.
- Mux callback refreshes IOM status, rejects unready orientation/role, then dispatches safe, USB, DP, Thunderbolt, or USB4 PMC commands according to `state->mode` and `state->alt`.

## Dependencies
- Depends on ACPI, Intel SCU IPC, platform devices, fwnode child properties, USB role switch, Type-C mux APIs, USB PD, DP, Thunderbolt, USB4 data structures, debugfs, and USB debug root.
- IOM status support is keyed to ACPI HIDs such as `INTC1072`, `INTC1079`, `INTC107A`, and `INTC10EA`.

## Integration Points
- Platform ACPI match is `"INTC105C"`.
- Child fwnodes provide `usb2-port-number`, `usb3-port-number`, and optional `sbu-orientation`/`hsl-orientation`.
- Exposes switch/mux/role-switch devices for Type-C controller consumers and debugfs `iom_status` per port.

## Risks
- PMC commands may return busy; the driver retries only a bounded number of times.
- Correct behavior depends on IOM status offsets and sizes matching platform ACPI IDs.
- Existing IOM activity can short-circuit commands; stale status reads could skip needed reconfiguration.
- Multi-port cleanup on partial probe failure unregisters all array entries and must tolerate uninitialized entries.
- USB4 active-cable/retimer conditionals are hardware-HID sensitive and easy to regress.

## Test/Build Signals
- Kconfig symbol is `TYPEC_MUX_INTEL_PMC`; dependencies include ACPI and `INTEL_SCU_IPC`.
- Runtime signals include registered role/switch/mux devices for each child node, successful debugfs status reads, PMC IPC success/failure codes, connect/disconnect during role changes, and DP HPD propagation.
