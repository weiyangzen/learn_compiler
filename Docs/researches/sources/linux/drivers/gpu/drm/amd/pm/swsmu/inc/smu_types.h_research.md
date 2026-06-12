# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_types.h

## Purpose
This header defines the common SMU naming universe shared across ASIC generations: driver-level message IDs, clock types, feature bits, message flags, and firmware capability flags. It is the abstraction layer that board-specific mapping tables translate into firmware-specific PPSMC IDs.

## Important APIs/Data Structures
- `SMU_MESSAGE_TYPES` macro list and `enum smu_message_type` ending at `SMU_MSG_MAX_COUNT`.
- `enum smu_clk_type` for clocks, overdrive pseudo-clocks, PCIe, and GL2 clock domains.
- `SMU_FEATURE_MASKS` macro list and `enum smu_feature_mask` ending at `SMU_FEATURE_COUNT`.
- Message flags: `SMU_MSG_VF_FLAG`, `SMU_MSG_RAS_PRI`, and `SMU_MSG_NO_PRECHECK`.
- Firmware capability flag: `SMU_FW_CAP_RAS_PRI`.

## Control Flow
The header uses macro remapping: `__SMU_DUMMY_MAP` is first defined to generate `SMU_MSG_*` enum entries from `SMU_MESSAGE_TYPES`, then redefined to generate `SMU_FEATURE_*_BIT` entries from `SMU_FEATURE_MASKS`. Runtime control flow happens later when common SMU helpers use these enums to index mapping tables.

## Dependencies
- No direct include dependencies in this file.
- Requires all mapping table users to size arrays with `SMU_MSG_MAX_COUNT`, `SMU_CLK_COUNT`, and `SMU_FEATURE_COUNT`.
- Depends on board-specific files providing valid common-to-ASIC maps for supported entries.

## Integration Points
- Used by SMU version headers, board PPT files, `cmn2asic_msg_mapping`, `cmn2asic_mapping`, and feature-bit helpers.
- Provides the common enum inputs for mailbox sends, DPM clock queries, feature enable masks, and overdrive operations.
- The message list includes power, display, RAS, reset, media, I2C, metrics, and newer SMU 15 GL2/FCLK controls.

## Risks
- Enum order is ABI-like inside the driver because mapping arrays are indexed by these values.
- Adding a message or feature requires all relevant ASIC maps to either map it or intentionally leave it unsupported.
- The macro-list style is compact but makes accidental duplicate or misplaced entries hard to spot in review.

## Test/Build Signals
- Array-size mismatches in board mapping tables are compile-time signals.
- Runtime unsupported-message paths expose missing mappings when common code asks for an unmapped enum.
