# Research: sources/linux/include/linux/usb/pd_ado.h

## Purpose
Defines helpers for USB PD Alert Data Objects (ADO).

## Important APIs/Data Structures
Macros define ADO field shifts/masks for alert type, fixed battery, and hot-swappable battery fields. Alert type bits include battery status change, OCP, OTP, operating-condition change, source input change, and OVP. Inline helpers `usb_pd_ado_type`, `usb_pd_ado_fixed_batt`, and `usb_pd_ado_hot_swap_batt` extract fields from a 32-bit ADO.

## Control Flow
PD policy code receives or constructs an Alert message, then uses these helpers to classify alert causes and identify affected battery slots.

## Dependencies
Depends on `linux/bits.h` for `BIT` and on fixed-width integer types.

## Integration Points
Used by USB PD policy and Type-C/charger code handling PD Alert messages.

## Risks
ADO fields are compact bitfields; interpreting bit masks as enum values or vice versa can mis-handle multi-alert objects. Battery slot numbering must match PD partner expectations.

## Test/Build Signals
Signals include parsing alert messages with multiple type bits, extracting fixed and hot-swap battery fields, and policy responses to OCP/OTP/OVP alerts.
