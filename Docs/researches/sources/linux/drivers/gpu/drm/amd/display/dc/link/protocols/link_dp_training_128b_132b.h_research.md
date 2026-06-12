# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.h

## Purpose
`link_dp_training_128b_132b.h` declares the 128b/132b-specific DP link-training interface used by the generic training dispatcher.

## Important APIs/Data Structures
The exported functions are `dp_perform_128b_132b_link_training`, `decide_128b_132b_training_settings`, and `dp_decide_128b_132b_lttpr_mode`. They operate on `struct dc_link`, `struct link_resource`, `struct dc_link_settings`, and `struct link_training_settings`.

## Control Flow
The header has no executable flow. It separates setting initialization from actual 128b/132b training execution, allowing generic code to select the encoding-specific sequence after choosing link settings.

## Dependencies
It includes `link_dp_training.h`, inheriting common link-training types and helper declarations. The C implementation adds DPCD, PHY, capability, and 8b/10b training dependencies.

## Integration Points
`link_dp_training.c` includes this header to delegate UHBR/128b-132b training and LTTPR mode selection. Capability detection and fallback policy determine when this interface is reached by reporting 128b/132b-capable link settings.

## Risks
Callers must pass already chosen 128b/132b link settings; the header does not enforce encoding. The LTTPR mode decision is intentionally simple in the implementation, so changes to LTTPR policy need careful coordination with generic training.

## Test/Build Signals
Build validation catches prototype drift. Runtime signals include generic training successfully dispatching to this sequence for UHBR rates and returning specific 128b/132b training result codes.
