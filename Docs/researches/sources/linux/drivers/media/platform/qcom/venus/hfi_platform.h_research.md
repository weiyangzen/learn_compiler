# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_platform.h

## Purpose
`hfi_platform.h` defines the shared platform capability and operation model for Venus HFI versions. It is the contract between static platform tables, capability parsing, buffer sizing, and load/frequency selection code.

## Important APIs/Data Structures
Constants define maximum array sizes for planes, raw formats, capability entries, allocation modes, codec entries, and sessions. `struct raw_formats` stores an HFI buffer type and HFI color format. `struct hfi_plat_caps` stores all advertised or static capabilities for one codec/domain pair: codec bit, domain, dynamic buffer-mode support, `struct hfi_capability` entries, profile/level entries, raw formats, and a v1-only validity flag.

`struct hfi_platform_codec_freq_data` maps a V4L2 pixel format and session type to VPP, VSP, and low-power frequencies. `struct hfi_platform` is a callback table for frequency lookup, codec mask generation, static capabilities, and optional buffer requirements.

## Control Flow
There is no executable control flow in the header. Runtime users obtain a `struct hfi_platform` through `hfi_platform_get()`, then call available callbacks. Capability arrays are copied or updated by `hfi_parser.c`; frequency data is consulted by helper and power-management paths.

## Dependencies
The header depends on HFI base declarations from `hfi.h`, buffer parameter declarations from `hfi_plat_bufs.h`, helper HFI structs from `hfi_helper.h`, Linux integer types, and V4L2 pixel format constants.

## Integration Points
`hfi_platform_v4.c` and `hfi_platform_v6.c` instantiate `hfi_plat_v4` and `hfi_plat_v6`. `hfi_platform.c` dispatches to them. `hfi_parser.c` copies static `hfi_plat_caps` into `core->caps`, while decoder format negotiation and PM helpers consume the capability and frequency results.

## Risks
The fixed maxima must be large enough for both firmware-parsed and static capability sets. Silent append refusal in parser helpers can hide truncated capability data. The `codec` field is a bitmask, not a V4L2 fourcc, while frequency tables use V4L2 pixel formats; mixing those representations at call sites would produce misses.

## Test/Build Signals
Compilation validates all platform callback signatures and exported platform objects. Runtime signals include complete codec enumeration, expected format/profile/level lists, nonzero frame-size limits, and correct v4/v6 buffer requirement dispatch.
