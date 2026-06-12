# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_imx.h

## Purpose
`ci_hdrc_imx.h` defines the interface between the i.MX ChipIdea glue driver and the i.MX usbmisc companion driver.

## Important APIs/Data Structures
`struct imx_usbmisc_data` carries the companion device pointer, controller index, over-current configuration, power polarity, external VBUS divider, ULPI/HSIC flags, external ID/VBUS flags, USB PHY pointer, runtime available role, and PHY tuning values. Declared functions include `imx_usbmisc_init`, `imx_usbmisc_init_post`, `imx_usbmisc_hsic_set_connect`, `imx_usbmisc_charger_detection`, `imx_usbmisc_suspend`, `imx_usbmisc_resume`, and `imx_usbmisc_pullup`.

## Control Flow
The header does not execute code. `ci_hdrc_imx.c` fills the data structure from device tree and runtime role information, then calls usbmisc functions during probe, post-probe, suspend/resume, HSIC events, charger detection, and pullup changes.

## Dependencies
It uses `struct device`, `struct usb_phy`, and `enum usb_dr_mode` types through including context. The implementation of these prototypes is in the usbmisc driver outside this work item.

## Integration Points
The i.MX glue uses this contract to coordinate controller setup with SoC-specific analog/misc registers. The `available_role`, `ext_id`, and `ext_vbus` fields let usbmisc choose wakeup and external connector behavior after the generic core has reported actual role availability.

## Risks
The struct is a cross-file ABI inside the driver family; adding fields requires keeping initializer and usbmisc implementation behavior aligned. Several bitfields encode device-tree policy, so missing or conflicting DT properties can produce wrong over-current or wakeup behavior. Function callers tolerate NULL usbmisc data in some paths, but usbmisc implementations must do the same if called with optional data.

## Test/Build Signals
Build signals are successful compilation of i.MX glue and usbmisc implementation. Runtime signals include usbmisc init/post-init success, correct HSIC and charger notifications, and suspend/resume working with the provided `available_role` and wakeup configuration.
