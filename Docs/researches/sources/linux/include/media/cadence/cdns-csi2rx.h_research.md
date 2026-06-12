# Research: sources/linux/include/media/cadence/cdns-csi2rx.h

## Purpose
This header exposes a Cadence CSI-2 receiver helper used to negotiate pixels-per-clock on a V4L2 subdevice output interface.

## Important APIs/Data Structures
- `cdns_csi2rx_negotiate_ppc(struct v4l2_subdev *subdev, unsigned int pad, u8 *ppc)` is the sole exported API. It accepts a subdevice, source pad number, and in/out requested pixels-per-clock value.

## Control Flow
A consumer passes the relevant CSI-2 RX subdevice and output pad along with the desired `ppc`. The implementation is expected to validate the request against hardware or connected-entity capabilities and update the pointed value to the negotiated result.

## Dependencies
The header depends on `<media/v4l2-subdev.h>` for `struct v4l2_subdev` and on standard kernel integer types through that include path.

## Integration Points
It is a narrow bridge between Cadence CSI-2 receiver drivers and other V4L2 media-pipeline components that need to agree on output bus throughput. It likely participates during format negotiation or pipeline setup before streaming starts.

## Risks
The pointer parameter is mutable, so callers must treat `*ppc` as an output as well as a request. Pad numbering must match the subdevice's media entity layout. Because no inline fallback is provided, builds need the corresponding implementation whenever this symbol is referenced.

## Test/Build Signals
Build validation is symbol resolution against the Cadence CSI-2 RX implementation. Functional tests should cover valid pads, invalid pads, unsupported pixel-per-clock requests, and negotiation with connected sensors or receivers that constrain the data rate.
