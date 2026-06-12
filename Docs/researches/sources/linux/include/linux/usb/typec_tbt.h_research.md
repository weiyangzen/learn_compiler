# Research: sources/linux/include/linux/usb/typec_tbt.h

## Purpose
Defines Thunderbolt alternate-mode constants and VDO bit helpers for USB Type-C. It captures Intel SVID values, modal state, cable capability fields, and enter-mode VDO construction bits used by TBT altmode code.

## Important APIs/Data Structures
Exports `USB_TYPEC_VENDOR_INTEL`, `USB_TYPEC_TBT_SID`, `TYPEC_TBT_MODE`, `typec_thunderbolt_data`, and macros for TBT adapter type, cable speed, rounded/non-rounded support, optical/retimer/link-training flags, and enter-mode cable-speed flags.

## Control Flow
Thunderbolt altmode logic decodes cable and adapter VDOs using these macros, decides whether the cable and partner support the requested mode, then constructs an Enter Mode payload with speed and active-cable information. This header supplies constants only; state transitions live in the TBT altmode driver.

## Dependencies
Includes `linux/usb/typec_altmode.h` and `linux/bitfield.h`. It relies on Type-C modal state definitions and USB PD VDM infrastructure provided through the altmode layer.

## Integration Points
Integrated by Type-C Thunderbolt alternate-mode support, USB4/TBT routing code, muxes, and retimers that need cable speed or active-cable information before lane routing.

## Risks
Incorrect cable-speed or active/passive interpretation can overdrive unsupported links. Vendor-specific bits are exposed as macros, so drivers must avoid treating them as universal capability guarantees. Cable VDO revision differences require careful validation by the caller.

## Test/Build Signals
Compile signals are Thunderbolt altmode users. Runtime signals include correct TBT mode entry, cable capability reporting, active-cable handling, and fallback when non-TBT partners or cables are attached.
