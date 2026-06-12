# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_relay_communication_abi.h

## Purpose
This header documents the GuC-mediated relay transport used for VF/PF communication and defines generic relay message size limits and relay error codes.

## Important APIs/data structures
- `GUC_RELAY_MSG_MIN_LEN` and `GUC_RELAY_MSG_MAX_LEN` bound the HXG relay payload embedded in SR-IOV GuC actions.
- The `static_assert` verifies that PF-to-GuC relay messages reserve more metadata than VF-to-GuC relay messages, matching the maximum payload calculation.
- `GUC_RELAY_ERROR_*` maps cross-OS relay failures to errno-like numeric values.

## Control flow
There is no executable logic. VF and PF drivers exchange ordinary HXG relay messages as opaque payloads; GuC wraps them in VF-to-GuC, GuC-to-PF, PF-to-GuC, or GuC-to-VF SR-IOV actions while preserving the relay identifier used for matching.

## Dependencies
It includes `<linux/build_bug.h>`, `guc_actions_sriov_abi.h`, `guc_communication_ctb_abi.h`, and `guc_messages_abi.h`. The size limits depend on CTB dword capacity and SR-IOV wrapper header lengths.

## Integration points
The header connects SR-IOV action wrappers with higher-level VF/PF relay actions. Relay routers, message allocators, and error encoders use its maximum payload and error code definitions.

## Risks
The include relationship is circular by design with SR-IOV action definitions relying on relay limits and relay limits relying on SR-IOV wrapper lengths; the include guards and static assertion are important. If wrapper message length changes, maximum relay payload changes too.

## Test/build signals
The compile-time static assertion is the primary structural check. Runtime signals include successful forwarding in both VF-initiated and PF-initiated flows, correct RID matching, and relay failures reported with the defined error codes.
