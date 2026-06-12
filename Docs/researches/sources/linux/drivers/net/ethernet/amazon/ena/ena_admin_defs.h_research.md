# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_admin_defs.h

## Purpose

This header defines the ENA admin queue ABI between the driver and device firmware. It contains opcodes, feature IDs, completion statuses, capability IDs, stats layouts, queue creation commands, feature command payloads, asynchronous event layouts, PHC response layout, and bit masks for packed fields.

## Important APIs/Data Structures

- Admin command enums include `ena_admin_aq_opcode`, `ena_admin_aq_completion_status`, `ena_admin_aq_feature_id`, `ena_admin_aq_caps_id`, and AENQ group/syndrome enums.
- Queue management structures include `ena_admin_aq_create_sq_cmd`, `ena_admin_acq_create_sq_resp_desc`, `ena_admin_aq_create_cq_cmd`, and destroy command/response structures.
- Feature structures cover device attributes, max queues, max queues extended, LLQ, MTU, host attributes, interrupt moderation, link config, AENQ config, stateless offloads, RSS hash function/input/control/indirection, hardware hints, and PHC.
- Stats structures include basic stats, ENI stats, ENA SRD stats/info, and customer metrics.
- `ena_admin_aq_entry`, `ena_admin_acq_entry`, and `ena_admin_aenq_entry` are the generic submission, completion, and async event entries.
- The final mask/shift macros encode and decode packed fields in command and completion descriptors.

## Control Flow

The header itself has no execution flow. Runtime flow is command/response oriented: `ena_com.c` fills these structures, posts admin commands, receives completions with matching command IDs and phase bits, and interprets returned feature or statistics unions.

## Dependencies

The header depends on common ENA memory address definitions from `ena_common_defs.h` and kernel bit macros such as `BIT()` and `GENMASK()` through included context. It is consumed by the ENA communication layer and datapath code.

## Integration Points

`ena_com.c` uses these layouts for admin command execution, feature negotiation, queue creation/destruction, RSS configuration, PHC configuration, AENQ handling, device reset policy, and stats retrieval. `ena_com.h` embeds many of the feature and queue structures in driver-owned state.

## Risks

This file is firmware ABI. Incorrect struct layout, field width, bit mask, or enum value can break device communication even if C compilation succeeds. Many unions overlay raw arrays with structured responses, so size assumptions matter. Feature support checks rely on `feature_id` values being usable as bit positions in `supported_features`.

## Test/Build Signals

Build confirms C syntax and referenced type availability. Runtime signals include successful admin queue initialization, `GET_FEATURE` responses parsed correctly, IO queue creation, RSS programming, AENQ events decoded, stats returned, PHC configuration accepted, and device reset timeout fields interpreted correctly.
