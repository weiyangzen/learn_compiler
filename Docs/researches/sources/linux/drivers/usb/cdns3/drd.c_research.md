# Research: sources/linux/drivers/usb/cdns3/drd.c

## Purpose
`drd.c` programs Cadence dual-role-device OTG hardware. It detects controller register layout/version, configures OTG/host/device mode, reads ID and VBUS state, handles OTG IRQs, switches PHY modes, and exposes helpers used by host and gadget role drivers.

## Important APIs/Data Structures
Exported helpers include `cdns_get_id`, `cdns_get_vbus`, `cdns_clear_vbus`, `cdns_set_vbus`, `cdns_is_host`, `cdns_is_device`, `cdns_drd_init`, `cdns_drd_exit`, `cdns_drd_update_mode`, `cdns_drd_host_on/off`, `cdns_drd_gadget_on/off`, and `cdns_power_is_lost`. The implementation uses register maps from `drd.h`: v0 legacy, v1 CDNS3, v2 CDNSP, common command/status/state, and interrupt registers.

## Control Flow
`cdns_drd_init` maps `otg_res`, detects v0 by a zero command register or v1/v2 by DID, sets common register pointers, enables quirks such as suspend residency, derives `cdns->dr_mode` from strap bits, requests a threaded shared OTG IRQ, and verifies hardware ready state. `cdns_drd_update_mode` delegates to `cdns_set_mode` or OTG initialization. OTG IRQ top half checks enabled ID/VBUS events, clears interrupt vector bits, and wakes the threaded handler; the thread calls `cdns_hw_role_switch`.

## Dependencies
It depends on `core.c` for role transitions and on Linux IO, IRQ, polling, delay, PHY, and USB OTG APIs. It uses bit definitions from `drd.h` and writes controller command/status registers directly.

## Integration Points
Host and gadget role drivers call `cdns_drd_host_on/off` and `cdns_drd_gadget_on/off` before registering or after unregistering their child drivers. `core.c` calls `cdns_drd_init`, `cdns_drd_update_mode`, and `cdns_power_is_lost` during probe and PM resume. CDNSP gadget code may use exported VBUS override helpers.

## Risks
Version detection is register-layout sensitive; a mismatched DID or unexpected nonzero v0 command register can reject hardware. Poll timeouts for xHCI/device readiness directly fail role starts. PHY mode transitions happen after hardware command completion; failures from `phy_set_mode` are not checked. OTG IRQ handling ignores events while `in_lpm`, relying on separate wakeup handling.

## Test/Build Signals
Build signals include successful compilation for CDNS3 and CDNSP controller versions. Runtime signals include correct strap-derived mode, no timeout waiting for host/device ready, ID/VBUS IRQs causing role changes, and resume after power loss reprogramming `simulate`/mode state.
