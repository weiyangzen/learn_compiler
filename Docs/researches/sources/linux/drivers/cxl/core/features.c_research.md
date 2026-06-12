# Research: sources/linux/drivers/cxl/core/features.c

## Purpose
This file implements CXL mailbox feature discovery, generic get/set feature transport, and a restricted FWCTL-facing RPC layer for userspace feature access. Its job is to turn raw feature mailbox commands into structured kernel state, classify kernel-exclusive features, and expose only safe user-visible feature operations.

## Important APIs and Data Structures
`struct cxl_features_state` is the per-device feature context stored at `cxlds->cxlfs`. It owns the discovered feature entry array and a back-pointer to the device state.

`get_supported_features()` builds a `struct cxl_feat_entries` array by repeatedly issuing `CXL_MBOX_OP_GET_SUPPORTED_FEATURES` until all feature descriptors have been collected.

`cxl_get_feature()` is the generic multi-transfer read helper. It repeatedly sends `CXL_MBOX_OP_GET_FEATURE`, advances offsets, and accumulates the payload into the caller buffer.

`cxl_set_feature()` is the generic write helper. It handles one-shot or multi-phase `CXL_MBOX_OP_SET_FEATURE` transfers and manages INITIATE/CONTINUE/FINISH/FULL transfer flag selection.

FWCTL-facing helpers are `cxlctl_get_supported_features()`, `cxlctl_get_feature()`, `cxlctl_set_feature()`, `cxlctl_validate_set_features()`, and `cxlctl_fw_rpc()`.

## Control Flow
Initialization starts in `devm_cxl_setup_features()`. It first checks the mailbox feature capability level, allocates `cxl_features_state`, populates its feature table with `get_supported_features()`, stores it on `cxlds`, and registers `free_cxlfs()` as the managed teardown action.

Feature enumeration is batched. `get_supported_features()` first asks the device for the total count, allocates storage sized to that count, then loops over mailbox-sized windows. Each response is validated against entry size and reported count before entries are copied into the final array. During copy, kernel-exclusive UUIDs are counted so the FWCTL path knows whether any user-visible features remain.

Read access is offset-based. `cxl_get_feature()` keeps issuing GET FEATURE commands until the requested logical payload size has been received or a command fails. It reports mailbox return codes back to callers that care about device-level completion reasons.

Write access is chunked similarly. `cxl_set_feature()` allocates a transfer buffer sized to the device mailbox payload, emits either a full transfer or an initiate/continue/finish sequence, and treats mailbox payload size as the limiting transport unit.

The FWCTL path is intentionally policy-heavy. `cxlctl_validate_hw_command()` only allows GET SUPPORTED FEATURES, GET FEATURE, and SET FEATURE. `cxlctl_validate_set_features()` then checks that the chosen feature is changeable, has comprehensible effects bits, is not a background command, and that the caller scope is strong enough for immediate or reset-delayed changes.

## Dependencies
This file depends on the core mailbox transport through `cxl_internal_send_cmd()`.

It also depends on the generic CXL memdev/device state objects and on the Linux FWCTL subsystem for the user-facing RPC transport.

`edac.c` uses the feature helpers in this file as its primary transport for patrol scrub, ECS, sparing, and PPR feature payloads.

## Integration Points
`to_cxlfs()` exports the feature state for other CXL core files.

`devm_cxl_setup_features()` is the main integration hook for device bring-up; once it succeeds, other code can query feature metadata and send feature mailbox traffic.

`devm_cxl_setup_fwctl()` registers a `fwctl_device` only if the device has at least one non-exclusive feature, so FWCTL exposure is automatically suppressed for kernel-only feature sets.

Exclusive UUID filtering is the key boundary with `edac.c`: patrol scrub, ECS, PPR, and sparing are intentionally reserved to kernel code even though they are represented in the common feature descriptor table.

## Risks
Enumeration trusts the device-reported feature count enough to size allocations. A buggy device can still force large allocations or repeated mailbox exchanges.

`cxl_set_feature()` assumes the payload header plus a minimum amount of feature data fit in the device mailbox. Small mailbox implementations are rejected, but there is no fallback transport.

FWCTL permission checks are effect-bit driven. If firmware misreports feature effects, userspace might be allowed too much or too little access.

The code rejects features with reserved effect bits to avoid unsafe interpretation, which is conservative but may make newer firmware features appear unsupported until the kernel is updated.

## Test and Build Signals
There are no dedicated tests in this file.

Compile and runtime signals are mailbox capability checks (`feat_cap`), exported symbols used by other CXL core code, FWCTL registration success, and device warnings such as the reserved-effects `dev_warn_once()` path.
