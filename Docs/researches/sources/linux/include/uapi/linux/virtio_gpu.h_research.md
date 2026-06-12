# Research: sources/linux/include/uapi/linux/virtio_gpu.h

## Purpose

`virtio_gpu.h` defines the virtio GPU device command ABI. It covers feature bits, control/cursor command types, command headers, 2D and 3D resource operations, display information, capsets, EDID, resource UUIDs, blob resources, host-visible mapping, scanout blobs, and config events.

## Important APIs/Data Structures

- Feature bits: virgl/3D, EDID, resource UUID, resource blob, and context init.
- `enum virtio_gpu_ctrl_type` defines 2D commands, 3D commands, cursor commands, success responses, and error responses.
- `struct virtio_gpu_ctrl_hdr` is the common command/response header with type, flags, fence ID, context ID, and ring index.
- Cursor structures: `virtio_gpu_cursor_pos` and `virtio_gpu_update_cursor`.
- 2D resource/display structures: rectangles, resource create/unref/flush, scanout, transfer-to-host, memory entries, backing attach/detach, and display-info response.
- 3D/context structures: boxes, 3D transfers, 3D resource creation, context create/destroy, context resource attach/detach, and command submit.
- Capset/EDID/config structures: capset info/data requests and responses, EDID request/response, `virtio_gpu_config`, and event flags.
- Format enum and blob resource structures: simple framebuffer formats, UUID assignment/response, blob create, scanout blob, map/unmap blob, and map-info cache flags.

## Control Flow

Drivers send command structs over the control virtqueue and cursor commands over the cursor virtqueue. A typical 2D path creates a resource, attaches guest backing memory, transfers pixels to host, sets scanout, and flushes regions. A 3D path creates contexts/resources, attaches resources to contexts, submits command streams, and transfers data. Feature negotiation gates virgl/3D commands, EDID queries, UUID assignment, blob creation, and context initialization. Fences use header flags and fence IDs to coordinate completion.

## Dependencies

The header includes `<linux/types.h>` and uses little-endian fields for command payloads. It relies on generic virtio transport/config behavior but defines GPU-specific commands locally.

## Integration Points

- Used by guest DRM/virtio-gpu drivers and host GPU renderers or emulators.
- Capsets integrate with virgl, gfxstream Vulkan, Venus, cross-domain, and DRM protocol discovery.
- EDID and display-info responses integrate with display mode selection.
- Blob and host-visible memory features integrate with modern GPU resource sharing and mapping.
- UUIDs integrate with resource export/import and cross-device sharing.

## Risks

Feature-gated commands must not be sent before negotiation. Resource IDs, context IDs, scanout IDs, memory-entry counts, and blob sizes must be validated to avoid leaks or corrupt rendering state. Flexible response arrays and command-following memory entries require correct sizing. Fence/ring-index flags affect synchronization. Cacheability flags for mapped blobs must be interpreted correctly for CPU mappings.

## Test/Build Signals

Build signals include UAPI compilation and struct-size/layout checks. Runtime tests should query display info, create/attach/flush/unref 2D resources, update cursor, query capsets, retrieve EDID, exercise 3D context/resource commands when virgl is negotiated, create/map/unmap blob resources, assign UUIDs, and verify error responses for invalid resource, context, scanout, and parameter values.
