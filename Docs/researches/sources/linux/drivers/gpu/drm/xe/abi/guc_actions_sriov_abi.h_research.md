# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_actions_sriov_abi.h

## Purpose
This header defines the Xe GuC SR-IOV action ABI used by physical-function and virtual-function drivers when they communicate through GuC firmware. It documents and encodes relay actions, VF lifecycle notifications, version negotiation, KLV update/query messages, VF control commands, and migration save/restore or resource-fixup messages.

## Important APIs/data structures
- `XE_GUC_ACTION_GUC2PF_RELAY_FROM_VF`, `XE_GUC_ACTION_PF2GUC_RELAY_TO_VF`, `XE_GUC_ACTION_GUC2VF_RELAY_FROM_PF`, and `XE_GUC_ACTION_VF2GUC_RELAY_TO_PF` define the GuC relay transport action numbers.
- `GUC_ACTION_VF2GUC_MATCH_VERSION`, `GUC_ACTION_PF2GUC_UPDATE_VGT_POLICY`, `GUC_ACTION_PF2GUC_UPDATE_VF_CFG`, `GUC_ACTION_PF2GUC_VF_CONTROL`, `GUC_ACTION_VF2GUC_VF_RESET`, `GUC_ACTION_VF2GUC_RESFIX_DONE`, `GUC_ACTION_VF2GUC_QUERY_SINGLE_KLV`, `GUC_ACTION_PF2GUC_SAVE_RESTORE_VF`, and `GUC_ACTION_VF2GUC_RESFIX_START` define virtualization management messages.
- Per-message `*_MSG_LEN`, `*_MSG_MIN_LEN`, `*_MSG_MAX_LEN`, and field masks describe exact HXG dword positions.
- Command and notification constants include `GUC_PF_NOTIFY_VF_*`, `GUC_PF_TRIGGER_VF_*`, `GUC_PF_OPCODE_VF_*`, and version wildcard values.

## Control flow
The file has no executable control flow. Runtime code builds or parses HXG messages using these constants: VF drivers negotiate version and send MMIO actions, PF drivers configure VGT and VF KLV buffers through CTB actions, GuC forwards relay payloads between VF and PF endpoints, and lifecycle events notify the PF about VF enable, FLR, pause, and fixup completion.

## Dependencies
It includes `guc_communication_ctb_abi.h`, which brings in CTB and HXG message size definitions used by the length macros. It also relies on relay payload limits from the relay communication ABI through the include relationship between the SR-IOV and relay headers.

## Integration points
The definitions are consumed by Xe GuC CTB/MMIO send paths, SR-IOV PF provisioning code, VF reset and migration flows, relay message dispatchers, and KLV buffer builders. The comments are part of the firmware ABI documentation and must stay synchronized with firmware expectations.

## Risks
Length macros and bit masks are firmware-facing ABI. A wrong minimum length, action number, or MBZ field mask can make host and GuC parse different dwords. Some actions are version-gated, especially resource-fixup markers and save/restore, so callers must negotiate compatibility before using newer fields. The duplicated numeric value for `GUC_PF_NOTIFY_VF_ENABLE` and `GUC_PF_NOTIFY_VF_FLR` is intentional only because the comments distinguish VFID context.

## Test/build signals
Build coverage comes from compiling Xe GuC SR-IOV code that includes the header. Runtime signals are successful VF/PF version negotiation, accepted KLV update counts, relay request/response matching by RID, and correct GuC notifications during FLR, pause, migration, and resource-fixup sequences.
