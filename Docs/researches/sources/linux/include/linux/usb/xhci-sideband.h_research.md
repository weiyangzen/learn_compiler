# Research: sources/linux/include/linux/usb/xhci-sideband.h

## Purpose
Defines xHCI sideband registration and notification APIs for external consumers that need access to xHCI endpoint ring and event-buffer resources. It models sideband devices, events, and endpoint ring lifecycle notifications.

## Important APIs/Data Structures
Important types are `xhci_sideband_type`, `xhci_sideband_notify_type`, `xhci_sideband_event`, and `xhci_sideband`. Public functions register/unregister sideband consumers, get transfer and event-buffer scatter-gather tables, check HCD support, remove interrupters, query interrupter IDs, and notify endpoint ring free events.

## Control Flow
A sideband consumer registers against a USB device and HCD, receives resource metadata for endpoint rings and event buffers, and is notified when endpoint rings are freed or removed. Inline stubs provide safe behavior when sideband support is not enabled.

## Dependencies
Includes scatterlist, USB, and USB HCD headers. It depends on xHCI internals for endpoint context limits, interrupter management, and ring-buffer ownership.

## Integration Points
Used by specialized xHCI sideband users that need to coordinate with the host controller outside normal URB submission, such as accelerator or offload paths.

## Risks
Endpoint ring and event-buffer ownership is highly lifetime-sensitive. Consumers must react to free notifications before touching stale DMA resources. The duplicated endpoint-context count notes a maintenance risk if xHCI core constants change.

## Test/Build Signals
Build signals include xHCI sideband-enabled configurations and stub builds. Runtime validation should cover registration, SG table retrieval, interrupter removal, endpoint-free notifications, hot-unplug, and unsupported-HCD fallback.
