# Research: sources/linux/drivers/usb/gadget/udc/bdc/bdc_cmd.c

## Purpose
This file implements synchronous command submission to the BDC command processor. It provides helpers used by endpoint, EP0, wakeup, and controller logic to configure/deconfigure endpoints, change device address, stall/reset/stop endpoints, move hardware dequeue pointers, and issue function-wake notifications.

## Important APIs and Data Structures
The main exported functions are `bdc_dconfig_ep()`, `bdc_config_ep()`, `bdc_ep_bla()`, `bdc_address_device()`, `bdc_function_wake_fh()`, `bdc_function_wake()`, `bdc_ep_set_stall()`, `bdc_ep_clear_stall()`, and `bdc_stop_ep()`. Internal helpers are `bdc_issue_cmd()`, `bdc_submit_cmd()`, and `ep_bd_list_reinit()`. They use `struct bdc`, `struct bdc_ep`, endpoint descriptors, super-speed companion descriptors, BD list DMA addresses, and command/status macros from `bdc.h`.

## Control Flow
`bdc_submit_cmd()` first verifies that `BDC_CMDSC` is not busy, then delegates to `bdc_issue_cmd()`, which writes command parameters, uses a write memory barrier, sets command bits, and polls for non-busy completion up to `BDC_CMD_TIMEOUT`. Completion codes are translated into Linux errors.

Endpoint configuration computes parameter words from descriptor type, max packet size, interval, burst, mult, and gadget speed, then issues an endpoint-config command and reinitializes the endpoint BD list. Clear-stall may first force a stall on non-EP0 endpoints, resets sequence number unless EP0, and notifies transfer restart. Stop endpoint validates software flags, sends an endpoint operation command, and sets `BDC_EP_STOP`.

## Dependencies
This file depends on `bdc.h`, `bdc_cmd.h`, `bdc_dbg.h`, Linux scatterlist/slab headers, USB descriptor helpers, DMA address helpers, and MMIO barrier semantics. It assumes callers hold appropriate controller locking; most calls originate from endpoint or UDC paths under `bdc->lock`.

## Integration Points
`bdc_ep.c` uses command helpers for endpoint enable/disable, stall, dequeue adjustment, and EP0 SET_ADDRESS. `bdc_udc.c` uses function-wake commands for remote wake behavior. `bdc_core.c` depends indirectly through endpoint and UDC operations after controller initialization.

## Risks
Commands are synchronous busy-polling operations and can fail with hardware timeout or invalid state. Descriptor-to-command parameter calculation differs by USB speed, making interval and burst encoding sensitive. `bdc_ep_clear_stall()` changes endpoint state and notifies hardware; sequence-number handling is special for EP0. Calling stop/config commands for endpoints with stale flags can produce invalid state errors.

## Test and Build Signals
Build checks the exported prototypes in `bdc_cmd.h`. Runtime signals include command parameter debug logs, command completion status logs, timeout errors, invalid state errors, and successful endpoint enumeration/configuration during host connect.
