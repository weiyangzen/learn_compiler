# Research: sources/linux/drivers/usb/misc/onboard_usb_dev.h

## Purpose
This header provides the shared platform data and OF match table for onboard USB device support. It encodes per-device power sequencing requirements and whether a matched device is an onboard hub.

## Important APIs/data structures
`MAX_SUPPLIES` limits each device profile to two regulator supplies. `struct onboard_dev_pdata` contains reset pulse width, post-power-on delay, regulator count, regulator names, and `is_hub`.

The file defines static pdata instances for Microchip, Parade, Realtek, TI, Bison, CoreChips, Cypress, Genesys, USB-A connector, VIA Labs, WCH, and XMOS devices. `onboard_dev_match[]` maps USB-style OF compatible strings to those pdata objects.

## Control flow
This header has no runtime control flow by itself. It is included by the platform driver and platform-device helper. The platform driver obtains a pointer from `device_get_match_data()` and uses the fields to request supplies, control reset timing, delay after power-on, and decide whether hub-specific sysfs policy should be visible.

## Dependencies
The header depends on OF device matching types being available in the including C file. The data assumes regulator names used in board device trees match the `supply_names` arrays.

## Integration points
`onboard_usb_dev.c` consumes `onboard_dev_match` for platform binding and power sequencing. `onboard_usb_dev_pdevs.c` uses the same match table to decide which USB child nodes should get platform devices. Device trees integrate through compatible strings like `usb424,5744`, `usbbda,5411`, or `usb-a-connector`.

## Risks
Adding a device with more than two supplies requires increasing `MAX_SUPPLIES` and auditing driver assumptions. Incorrect reset timing or supply names will cause probe failure or unreliable enumeration. The same pdata can be reused by multiple compatible strings, so changes to a shared object affect all mapped products. The `is_hub` flag controls suspend-policy visibility and default power behavior.

## Test/build signals
Build signals include successful inclusion by both C files and valid OF match table entries. Runtime signals include compatible strings matching expected pdata, regulator lookup with the listed names, correct reset and delay timing, and hub versus non-hub suspend-policy behavior.
