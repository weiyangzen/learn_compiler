# Research: sources/linux/drivers/media/platform/qcom/venus/hfi_helper.h

## Purpose
This header is the Venus HFI protocol catalog. It defines firmware domains, errors, events, flags, flush modes, properties, codecs, profiles, levels, color formats, buffer types, payload structs, packet headers, and helper accessors for version-sensitive buffer requirements.

## Important APIs/Data Structures
Important data structures include `enum hfi_version`, property payload structs such as `hfi_framesize`, `hfi_profile_level`, `hfi_buffer_requirements`, `hfi_uncompressed_format_select`, rate-control/quantization/HDR structs, `hfi_extradata_header`, `hfi_pkt_hdr`, `hfi_session_hdr_pkt`, and `hfi_session_pkt`. Inline helpers normalize swapped `hfi_buffer_requirements` fields for HFI 4xx.

## Control Flow
Only small inline accessors/mutators execute control flow, selecting the correct buffer-requirement field for HFI 4xx versus other versions.

## Dependencies
The file relies on kernel integer types and is included by HFI command, message, core, and helper code.

## Integration Points
Packet builders, message parsers, buffer helpers, codec capability parsing, and V4L2 control mapping all consume these constants and structs. Firmware command and response ABI alignment depends on this header.

## Risks
Large constant catalogs are prone to duplicate or conflicting values; this file includes intentional version-specific aliases and overlapping property IDs. ABI drift in struct definitions can silently break firmware communication. Buffer-requirement field swaps for HFI 4xx are a high-risk compatibility detail.

## Test/Build Signals
Build validates names and struct availability. Runtime signals include correct capability parsing, property get/set success, buffer requirement interpretation, format negotiation, and sane firmware error/event handling across HFI versions.
