# Research: sources/linux/drivers/usb/misc/ehset.c

## Purpose
This file implements a USB driver for EHSET electrical test fixtures. Binding to specific test fixture product IDs causes the parent hub port to enter USB 2.0 electrical or protocol test modes.

## Important APIs/data structures
The main logic is in `ehset_probe()` and `ehset_prepare_port_for_testing()`. The `ehset_id_table` maps vendor `0x1a0a` plus test product IDs to supported tests. `ehset_hub_list` lists hubs that need port power/enable cleared instead of normal suspend preparation.

## Control flow
When a fixture enumerates, probe obtains the test device, its parent hub, its hub port number, and the product ID. For SE0_NAK, J, K, and TEST_PACKET, probe prepares the hub port and then sends `USB_REQ_SET_FEATURE` with `USB_PORT_FEAT_TEST` and the requested USB test selector. Suspend/resume and single-step descriptor tests use explicit delays and control requests defined by the EHSET procedure.

The driver has no persistent device state. Disconnect is intentionally empty because the test command side effect happens in probe.

## Dependencies
The file depends on USB core, hub class request constants from `linux/usb/ch11.h`, synchronous control-message helpers, sleeps, and the externally declared `usb_device_match_id()` helper.

## Integration points
The integration point is the USB core match table for test fixture IDs. The driver sends control requests to the parent hub, not just the matched device. The single-step SET_FEATURE test is restricted to root hubs because it depends on HCD hub-control behavior.

## Risks
Probe performs hardware test side effects immediately and returns the control-message result, so binding this driver to the wrong device can disrupt the hub port. Timing is fixed with 15-second and 100-ms sleeps. Hub quirks are table driven and may need updates for additional fixtures. The driver assumes a valid parent hub and test port context.

## Test/build signals
Build signals include `MODULE_DEVICE_TABLE` and `module_usb_driver()`. Runtime signals include each product ID triggering its expected hub class request, correct root-hub rejection for unsupported single-step SET_FEATURE topology, and visible electrical test behavior on compliant test equipment.
