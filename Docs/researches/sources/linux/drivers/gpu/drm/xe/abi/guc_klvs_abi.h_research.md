# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_klvs_abi.h

## Purpose
This header defines GuC key-length-value encodings used for global GuC configuration, self configuration, virtual function configuration, and VGT policy programming.

## Important APIs/data structures
- `enum xe_guc_klv_ids` assigns stable keys for global, self, VF, and VGT policy configuration.
- `GUC_KLV_0_KEY`, `GUC_KLV_0_LEN`, and `GUC_KLV_n_VALUE` describe the generic KLV header and value dwords.
- `GUC_KLV_GLOBAL_CFG_*`, `GUC_KLV_SELF_CFG_*`, `GUC_KLV_VF_CFG_*`, and `GUC_KLV_VGT_POLICY_*` define per-key lengths and field masks.
- Engine and scheduling fields reuse definitions from `abi/guc_scheduler_abi.h`.

## Control flow
There is no executable code. Host code serializes KLV arrays into GGTT buffers, then GuC actions consume the buffers for self config, VF config, VGT policy, and query responses.

## Dependencies
The header includes `<linux/types.h>` and `abi/guc_scheduler_abi.h`. It depends on GuC engine class and scheduling constants for keys that encode execution resources and scheduling policies.

## Integration points
It is used by GuC initialization, CTB address publication, memory interrupt setup, SR-IOV VF provisioning, query-single-KLV handling, and policy update actions defined in the SR-IOV action ABI.

## Risks
KLV lengths are in dwords, and values may encode addresses split across low/high fields. A wrong key length can shift the next KLV and cause GuC to reject or misapply configuration. Virtualization keys must be kept compatible with negotiated GuC VF ABI versions.

## Test/build signals
Build signals are KLV builders compiling against the key and length macros. Runtime signals are GuC accepting KLV buffers, returning expected applied-count values, and VF configuration queries yielding the expected encoded values.
