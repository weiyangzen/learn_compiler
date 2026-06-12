# Research: sources/linux/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.c

## Purpose

This file adapts the raw FWHT codec to V4L2 pixel formats. It maps supported FourCC layouts to component pointers and strides, writes/validates FWHT compressed-frame headers, and exposes encode/decode helpers for vicodec.

## Important APIs/Data Structures

- `v4l2_fwht_pixfmts[]` lists supported raw formats and their layout properties, including YUV planar/semi-planar/packed, RGB/BGR, HSV, alpha variants, and greyscale.
- `prepare_raw_frame()` converts a V4L2 buffer pointer plus `v4l2_fwht_pixfmt_info` into `struct fwht_raw_frame` component pointers.
- Lookup APIs provide exact, indexed, and nth-compatible pixel-format discovery.
- `v4l2_fwht_encode()` fills `fwht_cframe_hdr` and invokes `fwht_encode_frame()`.
- `v4l2_fwht_decode()` validates header magic/version/dimensions/layout flags, updates colorimetry, prepares destination/reference frames, and invokes `fwht_decode_frame()`.

## Control Flow

- Encode computes luma and chroma strides from state and pixel format, prepares the raw frame, encodes with GOP-based I/P-frame selection, updates GOP count, then serializes header fields in network byte order.
- Decode checks state format and header magic/version, rejects unsupported resolution/layout changes, derives component count and chroma divisors from flags, prepares output and reference frame descriptors, and decodes the payload.
- Pixel-format lookup functions are linear scans over the static metadata table.

## Dependencies

- Linux errno/string helpers and V4L2 pixel-format definitions.
- Raw FWHT codec API from `codec-fwht.h`.
- State and metadata types from `codec-v4l2-fwht.h`.

## Integration Points

- Called by `vicodec-core.c` in `device_process()` for stateful encoder, stateful decoder, and stateless decoder paths.
- Header fields are later inspected by `vicodec-core.c` for source-change events, format negotiation, and stateless parameter updates.

## Risks

- Buffer pointer arithmetic in `prepare_raw_frame()` must match every supported FourCC exactly; mistakes corrupt chroma/alpha interpretation.
- Decode currently rejects resolution changes in this layer, while vicodec handles source-change signaling around the compressed header.
- GOP and reference-frame state must stay synchronized; P-frame decode with an incorrect reference produces invalid output.
- Header validation relies on both magic values and layout flags; inconsistent endian conversion would break interoperability.

## Test/Build Signals

- Build signal is clean linkage of `v4l2_fwht_*` functions into the `vicodec` module.
- Format tests should enumerate all table entries and verify compatible `VIDIOC_ENUM_FMT` filtering.
- Encode/decode tests should cover chroma subsampling variants, packed RGB/YUV layouts, alpha formats, greyscale, I-frame boundaries, and P-frame references.
