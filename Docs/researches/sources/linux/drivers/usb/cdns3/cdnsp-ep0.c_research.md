# Research: sources/linux/drivers/usb/cdns3/cdnsp-ep0.c

## Purpose
This file implements EP0 control-request handling for the CDNSP gadget driver. It parses setup packets, handles standard device requests that the controller/UDC layer must own, delegates function-specific requests to the active gadget driver, queues data/status-stage transfers, and stalls EP0 on invalid or failed requests.

## Important APIs/Data Structures
The main external entry points are `cdnsp_setup_analyze()` and `cdnsp_status_stage()`. Internal helpers include `cdnsp_ep0_stall()`, `cdnsp_ep0_delegate_req()`, `cdnsp_ep0_set_config()`, `cdnsp_ep0_set_address()`, `cdnsp_ep0_handle_status()`, feature handlers for device/interface/endpoint recipients, `cdnsp_ep0_set_sel()`, and `cdnsp_ep0_set_isoch_delay()`. State is stored in `struct cdnsp_device` fields such as `setup`, `setup_buf`, `ep0_preq`, `ep0_stage`, `three_stage_setup`, `ep0_expect_in`, `device_address`, `may_wakeup`, `u1_allowed`, `u2_allowed`, and `test_mode`.

## Control Flow
`cdnsp_setup_analyze()` is called after a setup event has populated `pdev->setup`. It traces the request, checks that a gadget driver is attached and the device is not unattached, recovers EP0 software state from a halted condition, removes any pending previous EP0 request, determines whether the transfer has a data stage, and routes standard requests to `cdnsp_ep0_std_request()` or other requests to the gadget driver `setup()` callback. On `USB_GADGET_DELAYED_STATUS` it leaves completion to the function driver; on errors it stalls EP0; for successful no-data requests it queues the status stage.

## Dependencies
This file depends on Linux USB gadget/composite definitions and local CDNSP gadget APIs. It calls command and request helpers such as `cdnsp_halt_endpoint()`, `cdnsp_gadget_giveback()`, `cdnsp_ep_enqueue()`, `cdnsp_ep_dequeue()`, `cdnsp_get_slot_ctx()`, `cdnsp_reset_device()`, and `cdnsp_setup_device()`.

## Integration Points
The ring event handler delivers setup packets to `cdnsp_setup_analyze()`. The gadget driver is called through `gadget_driver->setup()` with the CDNSP lock dropped. Endpoint feature requests integrate with endpoint halt/wedge state, while SET_ADDRESS and SET_CONFIGURATION integrate with slot/context setup and USB gadget state transitions.

## Risks
EP0 is highly stateful: incorrect `three_stage_setup`, `ep0_expect_in`, or halted-state recovery can break enumeration. Delegating while dropping the spinlock is necessary but exposes ordering assumptions around pending-list cleanup. Feature handling must preserve USB state rules, especially U1/U2, remote wakeup, test mode, and endpoint halt clearing.

## Test/Build Signals
Build signals include successful references to USB request constants and CDNSP helpers. Runtime signals are successful enumeration through SET_ADDRESS and SET_CONFIGURATION, correct GET_STATUS responses, feature set/clear behavior, delayed status support, and proper STALL behavior for invalid standard requests.
