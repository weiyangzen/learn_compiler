# Research: sources/linux/drivers/gpu/drm/bridge/nwl-dsi.h

## Purpose
This header defines the register map and bitfield helpers for the Northwest Logic MIPI DSI host controller used by `nwl-dsi.c`. It has no executable logic; it centralizes DSI host, DPI, APB packet, IRQ, packet-control, RX-header, and video-mode constants.

## Important APIs/Data Structures
- Host configuration offsets include lane count, noncontinuous clock, timing parameters, EOTP behavior, timeouts, wakeup, status, and RX error status.
- DPI offsets include pixel payload size, FIFO level, color coding, pixel format, sync polarity, video mode, horizontal/vertical porch and active dimensions, BLLP options, and virtual channel.
- APB packet offsets include TX payload, packet control, send trigger, packet status, FIFO levels, RX payload, and RX packet header.
- IRQ offsets and masks cover packet done, DPHY direction, FIFO over/underflow, RX header/payload received, BTA/LP/HS timeout, ECC, and CRC errors.
- Bitfield macros `NWL_DSI_WC`, `NWL_DSI_TX_VC`, `NWL_DSI_TX_DT`, `NWL_DSI_HS_SEL`, `NWL_DSI_BTA_TX`, `NWL_DSI_BTA_NO_TX`, `NWL_DSI_RX_DT`, and `NWL_DSI_RX_VC` are used to pack/unpack controller packet words.

## Control Flow
There is no runtime control flow in this header. Its constants are consumed by `nwl-dsi.c` during host configuration, DPI mode programming, packet transfer, RX parsing, and IRQ masking/status handling.

## Dependencies
- Requires Linux bit macros such as `BIT()`, `GENMASK()`, `FIELD_PREP()`, and `FIELD_GET()` through includers.
- The header is private to the NWL DSI driver directory and included directly by `nwl-dsi.c`.

## Integration Points
- Register offsets must match `nwl_dsi_regmap_config` in `nwl-dsi.c`, which uses 16-bit register addresses, 32-bit values, and 4-byte stride.
- Packet-control and RX-header bit definitions are tightly coupled to `nwl_dsi_begin_transmission()` and `nwl_dsi_read_packet()`.
- Video-mode constants map DRM/MIPI DSI mode flags to controller register values.

## Risks
- Any wrong offset or bitfield definition produces hardware misprogramming that may only appear as transfer timeouts or blank video.
- The comment `/* * DPI color coding */` is cosmetic, but the nearby constants are semantically important and easy to confuse with `NWL_DSI_PIXEL_FORMAT_*`.
- The header provides no type safety; misuse of packet TX vs RX macros is possible.

## Test/Build Signals
- Build validation is indirect through `nwl-dsi.c`.
- Runtime signals are successful host configuration, packet TX/RX completion, correct IRQ masking, and visible DPI video output on supported i.MX8 NWL DSI hardware.
