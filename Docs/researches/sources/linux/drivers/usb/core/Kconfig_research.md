# Research: sources/linux/drivers/usb/core/Kconfig

## Purpose
This file defines USB core policy and feature configuration symbols: device announcement logging, default persist behavior, initialization retry policy, dynamic minors, OTG options, USB port LED trigger, autosuspend delay, and default authorization mode.

## Important APIs and Data Structures
Key symbols are `USB_ANNOUNCE_NEW_DEVICES`, `USB_DEFAULT_PERSIST`, `USB_FEW_INIT_RETRIES`, `USB_DYNAMIC_MINORS`, `USB_OTG`, `USB_OTG_PRODUCTLIST`, `USB_OTG_DISABLE_EXTERNAL_HUB`, `USB_OTG_FSM`, `USB_LEDS_TRIGGER_USBPORT`, `USB_AUTOSUSPEND_DELAY`, and `USB_DEFAULT_AUTHORIZATION_MODE`.

## Control Flow
During kernel configuration, these symbols control compile-time features and default runtime policy. OTG options become visible when USB/PM prerequisites are satisfied. Integer options set defaults consumed by USB core code for autosuspend and authorization. Boolean options change enumeration logging, persistence defaults, retry behavior, minor allocation, product filtering, and external hub policy.

## Dependencies
The file depends on top-level USB, PM, LED trigger, USB PHY, and EXPERT symbols. It also selects `USB_PHY` for the OTG FSM option and feeds Makefile object selection for the OTG FSM and USB port LED trigger.

## Integration Points
USB core code uses these symbols across enumeration, device authorization, power management, hub policy, and usbfs/minor allocation. The local core Makefile builds `ledtrig-usbport.o` from `USB_LEDS_TRIGGER_USBPORT`; the common Makefile builds `usb-otg-fsm.o` from `USB_OTG_FSM`.

## Risks
Several settings are policy knobs with user-visible behavior: disabling persist can break mounted filesystems after power loss, default authorization can block devices, product-list enforcement can reject peripherals, and retry limiting changes enumeration timing. Embedded configurations need these values aligned with platform expectations.

## Test and Build Signals
Build signals include visibility and selection of OTG FSM and USB port LED trigger objects. Runtime signals include new-device log messages, default autosuspend delay, default `authorized` behavior, USB persist defaults, minor allocation behavior, and OTG hub/product restrictions matching the selected configuration.
