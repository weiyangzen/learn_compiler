# Research: sources/linux/drivers/extcon/extcon-usbc-cros-ec.c

## Purpose
This file implements an extcon provider for ChromeOS Embedded Controller USB-C/PD ports. It queries the EC for PD power, role, and mux state, then reports USB device, USB host, and DisplayPort extcon state with Type-C polarity, VBUS, SuperSpeed, and HPD properties.

## Important APIs/Data Structures
- `struct cros_ec_extcon_info` stores device, extcon, EC device, port ID, EC notifier, cached data role, power role, DisplayPort state, USB mux state, and power type.
- `usb_type_c_cable[]` exposes `EXTCON_USB`, `EXTCON_USB_HOST`, and `EXTCON_DISP_DP`.
- `cros_ec_pd_command()` wraps EC command allocation, transfer, and response copying.
- Query helpers fetch power type, mux state, current PD role, and number of PD ports.
- `extcon_cros_ec_detect_cable()` is the central state reconciliation function.

## Control Flow
Probe allocates state, gets the parent EC device, reads `google,usb-port-id` or uses platform ID, queries the EC for the number of PD ports, validates the port, registers the extcon device, advertises all relevant USB/DP extcon properties, initializes cached state, registers for EC host-event notifications, and performs forced initial detection.

Detection first queries power type, then role. `-ENOTCONN` from role query is treated as disconnected. For connected ports it derives data role from `PD_CTRL_RESP_ROLE_DATA`, power role from `PD_CTRL_RESP_ROLE_POWER`, and mux/DP/HPD state from `EC_CMD_USB_PD_MUX_INFO`. Wall-wart charger types can suppress a UFP data role so chargers are not reported as USB devices. If cached state changed, it updates extcon states and properties for USB, USB host, and DP, then syncs all three. If only HPD is asserted, it syncs DP HPD without changing the full state.

The notifier watches EC host events for PD MCU or USB mux changes and reruns detection. Resume forces detection so state is refreshed after suspend.

## Dependencies
- ChromeOS EC protocol and command definitions.
- Extcon provider APIs and extcon properties for VBUS, polarity, SuperSpeed, and DisplayPort HPD.
- Blocking notifier chain from `struct cros_ec_device`.
- OF property `google,usb-port-id` when a device node is present.

## Integration Points
- Binds as platform driver `extcon-usbc-cros-ec` with OF compatible `google,extcon-usbc-cros-ec`.
- Integrates EC PD state with legacy extcon USB, host, and DisplayPort consumers.
- Uses EC host events `EC_HOST_EVENT_PD_MCU` and `EC_HOST_EVENT_USB_MUX` as change notifications.
- Validates the selected port against `EC_CMD_USB_PD_PORTS`.

## Risks
- EC command failures abort detection and can leave stale extcon state.
- If mux-state query fails, the code assumes USB mux enabled, which may over-report SuperSpeed/USB capability.
- Wall-wart classification intentionally treats only proprietary and BC1.2 DCP as wall warts; some chargers are documented as potentially miscategorized.
- Notifier registration must be undone on initial detection failure and remove; missed unregister would leave callbacks into freed state.
- Cached-state comparisons ignore polarity and HPD except for the special HPD branch, so polarity-only changes may not trigger a full property refresh.

## Test/Build Signals
- Build requires ChromeOS EC protocol headers and extcon provider support.
- Runtime signals include successful PD port count query, port ID validation, extcon registration, notifier registration, and successful forced initial detection.
- Tests should cover no-cable, DFP/UFP roles, charger-only suppression, DisplayPort alt-mode with HPD, USB mux on/off, polarity changes, EC command failures, invalid port IDs, notifier-triggered updates, and resume refresh.
