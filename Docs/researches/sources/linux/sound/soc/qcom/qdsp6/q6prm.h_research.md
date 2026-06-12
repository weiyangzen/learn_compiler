# Research: sources/linux/sound/soc/qcom/qdsp6/q6prm.h

## Purpose

`q6prm.h` defines the LPASS clock/resource IDs and exported API used to control Q6 Proxy Resource Manager resources from other QDSP6 audio drivers.

## Important APIs/Data Structures

- `Q6PRM_LPASS_CLK_ID_*` constants cover MI2S bit/external/OSR clocks and codec macro clocks for WSA, VA, TX, RX, WSA2, and mixed RX/TX resources.
- `Q6PRM_LPASS_CLK_SRC_INTERNAL` and `Q6PRM_LPASS_CLK_ROOT_DEFAULT` define common clock attributes used by clock callers.
- `Q6PRM_HW_CORE_ID_LPASS` and `Q6PRM_HW_CORE_ID_DCODEC` identify vote-only hardware blocks.
- Function prototypes expose clock set, hardware vote, and hardware unvote operations.

## Control Flow

The header has no executable flow. It supplies numeric IDs consumed by `q6prm.c` and `q6prm-clocks.c`, which then translate clock framework operations into PRM GPR commands.

## Dependencies

It uses kernel fixed-width integer types and assumes callers have a device whose parent carries Q6PRM driver data.

## Integration Points

This is the contract between the Q6PRM service implementation, Q6DSP clock provider, and any LPASS backend that needs DSP-mediated clocks or core votes.

## Risks

These numeric IDs must match DSP firmware expectations. Adding new clocks without updating the provider table leaves the constants unused; updating the provider without correct IDs can program the wrong resource.

## Test/Build Signals

Compile-time signals are users resolving these prototypes and constants. Runtime validation comes from successful LPASS clock enable/disable and hardware vote/unvote operations on target hardware.
