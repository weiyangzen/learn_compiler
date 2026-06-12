# Research: sources/linux/include/linux/usb/otg.h

## Purpose
Declares generic USB OTG structures, capability flags, role helpers, and dual-role mode parsing APIs.

## Important APIs/Data Structures
`struct usb_otg` ties a USB PHY to host and gadget participants and includes callbacks for setting host, peripheral, VBUS, suspend, and power. `struct usb_otg_caps` stores SRP/HNP/ADP and HNP polling support. `usb_otg_state_string` formats OTG states. `enum usb_dr_mode` describes unknown, host, peripheral, OTG, and dual-role modes. `usb_get_dr_mode` and `usb_get_role_switch_default_mode` read device configuration.

## Control Flow
Controller and PHY drivers attach host/gadget objects to `usb_otg`, then call inline wrappers to set host/peripheral, VBUS, suspend, and power if callbacks exist. Dual-role controller code reads default mode from firmware and configures role behavior.

## Dependencies
Depends on USB PHY state definitions, USB bus/gadget forward declarations, and firmware/device parsing in implementations.

## Integration Points
Bridges PHY/OTG code with HCD and gadget subsystems, and with firmware-described dual-role policy.

## Risks
Missing callbacks return `-ENOTSUPP`, so role-management code must handle unsupported hardware. Incorrect default mode can expose a controller in the wrong role. OTG capability flags must align with descriptor and electrical behavior.

## Test/Build Signals
Signals include role setup from firmware, host/peripheral callback invocation, VBUS control, suspend transitions, OTG state string formatting, and dual-role fallback behavior.
