# Research: sources/linux/drivers/usb/dwc3/dwc3-omap.c

## Purpose
`dwc3-omap.c` is the TI OMAP/AM437x DWC3 wrapper driver. It manages the USBOTGSS wrapper registers, UTMI mailbox state, extcon-driven ID/VBUS notifications, optional VBUS regulator control, wrapper interrupts, and child DWC3 population.

## Important APIs/data structures
`struct dwc3_omap` stores device, IRQ, wrapper base, per-SoC register offsets, saved UTMI control, extcon notifiers/devices, and optional VBUS regulator. `enum dwc3_omap_utmi_mode` selects hardware or software UTMI OTG control. `enum omap_dwc3_vbus_id_status` names mailbox states. Key helpers include `dwc3_omap_set_mailbox()`, IRQ enable/disable functions, extcon notifiers, `dwc3_omap_map_offset()`, and `dwc3_omap_set_utmi_mode()`.

## Control flow
Probe validates OF, allocates state, gets IRQ and MMIO, obtains optional VBUS regulator, enables runtime PM, maps AM437x register offset differences, applies `utmi-mode`, registers extcon notifiers and initial mailbox state, populates child DWC3 devices, requests a threaded shared IRQ, and enables wrapper interrupts. The hard IRQ masks wrapper interrupts and wakes the thread; the thread clears misc/core statuses and unmasks. Extcon ID/VBUS events update UTMI bits and VBUS regulator state. System suspend saves UTMI control and disables IRQs; resume restores UTMI and IRQs; complete replays extcon state.

## Dependencies
Depends on platform MMIO/IRQ resources, OF platform children, extcon, optional regulator, runtime PM, and USB OTG constants.

## Integration points
Compatible strings are `ti,dwc3` and `ti,am437x-dwc3`. The driver bridges board-level extcon cable state to wrapper UTMI mailbox bits consumed by the DWC3 core/PHY side and owns wrapper interrupt acknowledgement around the child core.

## Risks
`dwc3_omap_complete()` assumes `omap->edev` is valid; platforms without an `extcon` property but with PM sleep enabled would need care. AM437x offset remapping is compatible-driven because wrapper revisions are not unique. Regulator enable/disable is tied to ID ground/float transitions, so extcon polarity errors affect VBUS power. IRQ masking/unmasking must stay balanced around the threaded handler.

## Test/build signals
Build requires extcon and regulator APIs plus PM sleep coverage. Runtime signals include correct initial mailbox from extcon, ID/VBUS cable transitions, wrapper IRQ clear/unmask behavior, AM437x offset operation, child DWC3 probe, and UTMI state restoration after suspend/resume.
