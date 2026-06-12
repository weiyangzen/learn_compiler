# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/hub.c

## Purpose

This file implements the root virtual USB hub behavior for the Aspeed vHub gadget controller. It supplies hub, configuration, device, qualifier, and string descriptors; handles standard and hub-class control requests on the vHub EP0; maintains per-port status and change bits; forwards reset, suspend, resume, connect, and wake events to downstream virtual devices; and initializes descriptor data from defaults or device tree overrides.

## Important APIs and Data Structures

- `ast_vhub_std_hub_request()` handles standard USB device, interface, and endpoint requests for the hub device.
- `ast_vhub_class_hub_request()` handles hub-class requests such as `GetHubStatus`, `GetPortStatus`, `GetHubDescriptor`, `SetPortFeature`, and `ClearPortFeature`.
- `ast_vhub_device_connect()` updates a port's connection and enable status when a downstream gadget connects or disconnects.
- `ast_vhub_hub_suspend()`, `ast_vhub_hub_resume()`, and `ast_vhub_hub_reset()` translate upstream bus events into downstream device calls and hub state changes.
- `ast_vhub_init_hub()` initializes hub speed state, wake work, and all descriptors.
- Static descriptor templates include `ast_vhub_dev_desc`, `ast_vhub_qual_desc`, `ast_vhub_conf_desc`, `ast_vhub_hub_desc`, and default English strings.
- Per-port state is stored in `struct ast_vhub_port` through `status` and `change`, with downstream device state in `p->dev`.

## Control Flow

During initialization, `ast_vhub_init_hub()` sets speed to unknown, initializes deferred wake work, and calls `ast_vhub_init_desc()`. Descriptor initialization copies static templates, applies optional device tree overrides for vendor ID, product ID, and revision, adjusts the device descriptor for forced USB 1 mode, sets the hub descriptor port count from `vhub->max_ports`, and either parses `vhub-strings` child nodes or installs the built-in string set.

Standard requests enter `ast_vhub_std_hub_request()`. On the first request, it samples `AST_VHUB_USBSTS` to determine full-speed or high-speed operation. Requests for address, status, features, configuration, descriptors, strings, and interface state are either handled locally using EP0 reply helpers or stalled. Device feature handling toggles remote wakeup or programs USB test mode. Endpoint feature handling only supports hub EP1 halt and updates `AST_VHUB_EP1_CTRL`.

Hub-class requests enter `ast_vhub_class_hub_request()`. Port status reads combine current status with change bits and always report power. Port feature setters handle suspend, reset, power, test, and indicator. Port reset calls `ast_vhub_port_reset()`, which marks reset state, invokes `ast_vhub_dev_reset()`, chooses a speed not exceeding upstream speed and driver max speed, then marks the port enabled with low/full/high-speed flags. Port feature clearers handle enable, suspend, power, indicator, and status-change clear bits.

Port and wake state changes go through `ast_vhub_change_port_stat()`, which updates status, derives change bits when requested, filters enable-change semantics for host compatibility, and updates the hub EP1 status-change bitmap. Device-initiated wakeups are deferred via `ast_vhub_wake_work()` to avoid recursive device calls while walking suspended ports.

## Dependencies

This file depends on USB chapter 9 and hub constants, gadget string helpers, Linux device tree parsing, workqueues, MMIO accessors, and the vHub structures and helpers in `vhub.h`. It calls downstream device helpers declared in `vhub.h`: `ast_vhub_dev_suspend()`, `ast_vhub_dev_resume()`, and `ast_vhub_dev_reset()`. It uses EP0 response helpers `ast_vhub_reply()` and `ast_vhub_simple_reply()`.

## Integration Points

`hub.c` is the upstream-facing control plane for the virtual hub. The vHub EP0 setup handler delegates standard hub requests here and hub-class requests here. EP1 status-change bits are written directly to hardware so the host sees port-change notifications. Device connect/disconnect paths from downstream gadget devices call `ast_vhub_device_connect()`. Bus-level interrupt handling calls hub suspend, resume, and reset functions. Device tree integration allows board-specific hub IDs and strings.

## Risks

Hub semantics are host-sensitive. Incorrect change-bit handling can prevent hosts from detecting attached downstream functions or can confuse operating systems that enforce USB hub behavior closely. Remote wakeup is tracked in software and also triggers hardware wake, so state must stay consistent across reset and suspend. Descriptor sizes must remain smaller than the EP0 buffer; the file uses `BUILD_BUG_ON()` for static descriptors but dynamically parsed strings can still stall if conversion output is too large.

Port reset currently enables the port immediately after downstream reset, with a comment that this should ideally be delayed. Speed selection depends on both upstream speed and gadget driver maximum speed. USB 1 forced mode only patches selected descriptor fields, so changes to descriptors may need matching fixups.

## Test and Build Signals

Build signals include successful compilation of descriptor structures, string descriptor code, and hub request constants. Runtime signals include clean host enumeration as a USB hub, correct response to `lsusb -v` descriptor requests, visible port-change interrupts on EP1 when downstream devices connect or disconnect, successful port reset and speed negotiation, correct suspend/resume callbacks into downstream devices, and no stalls for valid hub-class requests such as `GetPortStatus` and `ClearPortFeature(C_CONNECTION)`.
