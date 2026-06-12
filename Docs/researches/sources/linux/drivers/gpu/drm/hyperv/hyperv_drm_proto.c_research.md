# Research: sources/linux/drivers/gpu/drm/hyperv/hyperv_drm_proto.c

## Purpose
- Implements the Hyper-V synthetic video VMBus protocol used by the DRM driver.
- Negotiates protocol version, announces VRAM and display state, hides the hardware pointer, sends dirty rectangles, receives host messages, and discovers supported resolutions.

## Important APIs/Data Structures
- Protocol constants define VMBus ring size, timeouts, supported protocol versions, default Win8 display values, cursor limits, EDID/resolution block sizes, and version packing helpers.
- Message enums and structs model pipe headers, synthvid headers, version negotiation, VRAM location, screen situation, pointer position/shape, dirty rectangles, feature changes, and supported-resolution requests/responses.
- Public APIs are `hyperv_update_vram_location()`, `hyperv_update_situation()`, `hyperv_hide_hw_ptr()`, `hyperv_update_dirt()`, and `hyperv_connect_vsp()`.
- `hyperv_receive_sub()` and `hyperv_receive()` drain VMBus messages and complete synchronous waits.

## Control Flow
- `hyperv_connect_vsp()` opens the VMBus channel, negotiates the newest supported version, initializes default display limits, hides the hardware pointer, queries supported resolutions, and sets dirty-rectangle behavior from version support.
- Sending helpers fill a `struct synthvid_msg`, send it over VMBus, wait on `hv->wait`, and parse acknowledgement fields.
- Display situation updates announce active state, bits per pixel, width/height, and pitch.
- Dirty updates package a DRM rectangle into the protocol rectangle and send it when screen damage changes.
- Receive handling copies incoming messages into `recv_buf`, switches on message type, records responses, and completes waiters.

## Dependencies
- Depends on Hyper-V VMBus packet APIs, completions/timeouts, DRM rectangles, and the shared `hyperv_drm_device`.
- Protocol behavior depends on negotiated synthvid version thresholds, especially Win8/Win10 differences.

## Integration Points
- Called by the VMBus lifecycle in `hyperv_drm_drv.c` and by atomic/panic update paths in `hyperv_drm_modeset.c`.
- Populates max/preferred resolution fields used by connector mode enumeration and mode validation.

## Risks
- Synchronous waits rely on matching host responses; timeout or unexpected message ordering can fail probe or updates.
- Version negotiation controls feature behavior such as dirty updates and supported resolution discovery; wrong comparisons can break older hosts.
- Packet structs are protocol ABI layouts, so padding/field changes are high risk.
- Receive buffer size and VMBus packet size must remain sufficient for all supported messages.

## Test/Build Signals
- Build verifies Hyper-V VMBus API use and protocol struct references.
- Runtime signals include successful channel open, version negotiation logs/errors, VRAM acknowledgement, supported-resolution parsing, dirty update acknowledgements, and suspend/resume reconnects.
