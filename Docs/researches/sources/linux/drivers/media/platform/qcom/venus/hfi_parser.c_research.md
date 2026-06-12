# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_parser.c

## Purpose
`hfi_parser.c` turns firmware-advertised HFI capability/property blobs into `venus_core` capability state. It also falls back to static platform capability tables for HFI v4/v6 platforms where the platform implementation can provide authoritative data without parsing a firmware response.

## Important APIs/Data Structures
The exported API is `hfi_parser(struct venus_core *core, struct venus_inst *inst, void *buf, u32 size)`. The parser fills `core->dec_codecs`, `core->enc_codecs`, `core->codecs_count`, `core->max_sessions_supported`, and entries in `core->caps`. Internal helpers parse codec masks, max sessions, raw formats, profile/level arrays, capability arrays, and buffer allocation modes.

The central data structure is `struct hfi_plat_caps`, which stores one codec/domain pair plus caps, profile levels, raw formats, dynamic-buffer-mode support, and a `valid` bit used only by v1 parsing. The file also defines a small callback type used by `for_each_codec()` to append parsed data to matching capability entries.

## Control Flow
`hfi_parser()` first tries `hfi_platform_parser()`. If platform static capabilities are available and this is core-level parsing, it copies those caps into `core->caps` and returns success. Otherwise it validates word alignment, initializes codec/domain defaults for v1 instance parsing, clears caps for newer HFI versions, then walks the property blob one property at a time.

Each property ID advances the `words` pointer by a parser-specific byte count. `HFI_PROPERTY_PARAM_CODEC_SUPPORTED` seeds codec masks and calls `init_codecs()`. `HFI_PROPERTY_PARAM_CODEC_MASK_SUPPORTED` scopes following properties to a codec/domain mask. Raw formats, capabilities, profile/levels, and allocation modes are appended to all matching `hfi_plat_caps` entries. Unknown properties advance by one word.

## Dependencies
The parser depends on HFI property structs and constants from `hfi_helper.h`, codec/domain version checks from `core.h`, and static platform dispatch from `hfi_platform.c`. It relies on bit operations such as `for_each_set_bit()` and `hweight_long()`.

## Integration Points
System property and session property responses feed into `hfi_parser()`. Capability query helpers in `hfi_parser.h` and decoder setup code consume the resulting `core->caps`. Platform v4/v6 capability providers integrate through `hfi_platform_get()`, `hfi_platform_get_codecs()`, and the `capabilities` callback.

## Risks
The parser advances through variable-length firmware blobs using parser-returned sizes; an incorrect size calculation can desynchronize the whole parse. Some bounds checks compare counts against fixed maxima and silently drop data when append limits are reached. `parse_raw_formats()` computes final size using the last `num_planes`, so malformed mixed-plane entries are sensitive. Unknown properties advance only one word, which is safe only if the blob format permits that recovery.

## Test/Build Signals
Compile coverage comes from the Venus driver build including `hfi_parser.o`. Runtime signals include correct format enumeration, frame-size constraints, profile/level control values, dynamic buffer mode selection, and max session limits. Failures usually surface as `HFI_ERR_SYS_INSUFFICIENT_RESOURCES`, missing codecs, zero capability ranges, or V4L2 format negotiation failures.
