# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_fwif_stream.h

## Purpose
This header documents and defines the command stream extension header format used when commands are submitted to the kernel driver. It separates a fixed main stream from optional extension-stream data for GPU quirks and enhancements.

## Important APIs/Data Structures
- Stream layout documentation defines a 64-bit stream header, main stream data, and optional extension headers plus extension data.
- `PVR_STREAM_EXTHDR_TYPE_SHIFT`, `PVR_STREAM_EXTHDR_TYPE_MASK`, `PVR_STREAM_EXTHDR_TYPE_MAX`, `PVR_STREAM_EXTHDR_CONTINUATION`, and `PVR_STREAM_EXTHDR_DATA_MASK` define the generic extension header encoding.
- Geometry extension bits: `PVR_STREAM_EXTHDR_TYPE_GEOM0`, `PVR_STREAM_EXTHDR_GEOM0_BRN49927`, and `PVR_STREAM_EXTHDR_GEOM0_VALID`.
- Fragment extension bits: `PVR_STREAM_EXTHDR_TYPE_FRAG0`, `PVR_STREAM_EXTHDR_FRAG0_BRN47217`, `PVR_STREAM_EXTHDR_FRAG0_BRN49927`, and `PVR_STREAM_EXTHDR_FRAG0_VALID`.
- Compute extension bits: `PVR_STREAM_EXTHDR_TYPE_COMPUTE0`, `PVR_STREAM_EXTHDR_COMPUTE0_BRN49927`, and `PVR_STREAM_EXTHDR_COMPUTE0_VALID`.

## Control Flow
The documented parse flow is:
1. Read the 64-bit stream header and main stream length.
2. Parse fixed-layout main stream parameters for the GPU feature set.
3. If extension data is present, read one or more 32-bit extension headers.
4. Use the header type and data bitmask to determine which BRN/ERN payloads follow.
5. If a parameter appears in both main and extension streams, prefer the extension value.

## Dependencies
The file does not include headers directly, but it uses `BIT()`. Including code must ensure the bit macro is visible before this header is compiled.

## Integration Points
The extension bits correspond to feature/BRN-specific fields in client command structures, especially in `pvr_rogue_fwif_client.h`. Capability IDs in `pvr_rogue_fwif_dev_info.h` determine which extension data should be present for a given GPU.

## Risks
- All unused or reserved bits must be zero. Parsers should reject unknown bits outside each `*_VALID` mask.
- The continuation bit controls multi-header parsing; mishandling it can desynchronize extension payload decoding.
- The fragment valid mask currently includes only `BRN49927` even though `BRN47217` is defined, so callers must follow the explicit valid mask.
- Natural alignment of all parameters and headers is required; packed or unaligned streams can break decoding.

## Test/Build Signals
- Build coverage verifies macro visibility and syntax.
- Stream parser tests should cover no-extension streams, continuation headers, unknown bits, duplicate main/extension parameters, and each defined geometry/fragment/compute extension bit.
- Workload tests on BRN-affected GPUs validate that extension payloads are interpreted correctly.
