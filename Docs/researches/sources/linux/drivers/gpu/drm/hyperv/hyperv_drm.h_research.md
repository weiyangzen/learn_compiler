# Research: sources/linux/drivers/gpu/drm/hyperv/hyperv_drm.h

## Purpose
- Defines the shared Hyper-V DRM device structure and cross-file interfaces.
- Provides the object layout used by the driver lifecycle, modeset, and VMBus protocol layers.

## Important APIs/Data Structures
- `VMBUS_MAX_PACKET_SIZE` sizes the initialization and receive buffers.
- `struct hyperv_drm_device` embeds DRM plane/CRTC/encoder/connector objects, preferred/max mode data, VRAM resource/mapping fields, protocol completion/version fields, dirty-update state, packet buffers, and the owning `hv_device`.
- `to_hv()` converts a `struct drm_device` to the Hyper-V private object.
- Declares modeset init and protocol functions for VRAM location, screen situation, pointer hiding, dirty rectangles, and VSP connection.

## Control Flow
- This header has no runtime flow; it defines the shared state used during VMBus probe, mode-config initialization, atomic updates, panic flush, suspend/resume, and VSP messaging.

## Dependencies
- Requires DRM and Hyper-V VMBus types from including files.
- The embedded packet buffers assume protocol messages fit within `VMBUS_MAX_PACKET_SIZE`.

## Integration Points
- Included by all Hyper-V DRM implementation files in this work item.
- Acts as the contract between the KMS update path and protocol message sender.

## Risks
- The private structure combines DRM object lifetime, MMIO/VRAM mapping, protocol state, and buffers; changes must respect both DRM and VMBus lifetimes.
- Packet buffer sizing must stay aligned with protocol maximums to avoid truncation or overflow.
- `dirt_needed` controls whether atomic updates send dirty rectangles, so protocol negotiation must initialize it correctly.

## Test/Build Signals
- Compile success across Hyper-V files verifies declarations and private object layout.
- Runtime coverage includes probe, mode setting, dirty updates, suspend/resume, and VSP reconnect behavior.
