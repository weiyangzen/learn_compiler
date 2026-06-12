# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.h

## Purpose
`link_dp_capability.h` declares the DP link capability interface used by detection, validation, training, PHY, MST, eDP, and USB4/DPIA code. It is the public boundary for querying and deciding link capabilities without directly depending on internal `dc_link` capability layout.

## Important APIs/Data Structures
The header exports capability detection (`detect_dp_sink_caps`, `detect_edp_sink_caps`), max and verified capability queries, encoding-format decisions, LTTPR retrieval/parsing/count helpers, sink/branch/dongle presence predicates, FEC policy, 128b/132b signal checks, link setting decisions for DP/eDP/DSC/MST, source-specific DPCD writes, MST capability reads, fallback decisions, capability verification with retries, FRL bandwidth conversion, extended receiver cap overwrite, and ALPM support query. It depends on `struct dc_link`, `struct dc_stream_state`, `struct pipe_ctx`, `struct dc_link_settings`, and `struct link_resource`-related types through `link_service.h`.

## Control Flow
The header has no executable flow, but the API layout reflects the capability lifecycle: detect raw sink capabilities, derive maximum and verified capabilities, choose link settings for a stream, train/verify with fallback, and expose feature support such as FEC, LTTPR, MST, ALPM, and 128b/132b encoding.

## Dependencies
It includes `link_service.h` for display-core link, stream, pipe, capability, and setting types. Implementation details are hidden in `link_dp_capability.c`.

## Integration Points
This header is included by training, PHY, IRQ, DPIA, validation, detection, and commit code. It provides shared policy decisions such as `link_dp_get_encoding_format`, `dp_should_enable_fec`, and `decide_fallback_link_setting`, which must remain consistent across the DP stack.

## Risks
The header exposes broad policy APIs, so changes can affect many flows at once. Several functions mutate link state even though their names read like queries, such as capability detection and DPCD write helpers. Callers must understand whether they need reported, verified, preferred, or stream-minimum link settings.

## Test/Build Signals
Build validation catches mismatches with capability implementation and consumers. Runtime signals include successful detection, correct link setting decisions for SST/MST/eDP/DSC, FEC and LTTPR policy decisions, and verified link capability updates after training.
