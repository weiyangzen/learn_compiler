# Research: sources/linux/drivers/infiniband/hw/bnxt_re/debugfs.c

## Purpose
`debugfs.c` implements debugfs visibility and tuning hooks for `bnxt_re`. It exposes per-QP information, device resource watermarks, doorbell pacing counters, RoCE congestion-control parameters, and CQ coalescing settings.

## Important APIs/Data Structures
- `bnxt_re_register_debugfs()` and `bnxt_re_unregister_debugfs()` create/remove the global `bnxt_re` debugfs root.
- `bnxt_re_debugfs_add_pdev()` and `bnxt_re_debugfs_rem_pdev()` create/remove per-device directories.
- `bnxt_re_debug_add_qpinfo()` and `bnxt_re_debug_rem_qpinfo()` manage per-QP files under `QPs`.
- `struct bnxt_re_cc_param` and `struct bnxt_re_dbg_cc_config_params` bind debugfs files to congestion-control offsets.
- `struct bnxt_re_cq_coal_param` and `struct bnxt_re_dbg_cq_coal_params` bind files to CQ coalescing fields.
- Static file operations include QP read, CC read/write, device info show, and CQ coalescing show/write.

## Control Flow
Module initialization creates the top-level root. Per-device setup creates a directory named after the PCI device, then `QPs`, `cc_config`, `info`, and conditionally `cq_coal_cfg`. QP creation/removal adds or removes one read-only file named by QPN. QP reads format QPN, transport, state, MTU, timeout, destination QPN, shaper status, and rate limit. CC reads query firmware through `bnxt_qplib_query_cc_param()`, map the selected offset to a value, and copy it to userspace. CC writes parse a u32, fill a `bnxt_qplib_cc_param` with a single modify mask, and call `bnxt_qplib_modify_cc()`. CQ coalescing writes validate per-field bounds before updating `rdev->cq_coalescing`; reads return the current field.

## Dependencies
The file depends on Linux debugfs, seq_file, PCI, copy-from-user parsing helpers, RDMA address support, local qplib resource/SP/FP/RCFW headers, `bnxt_re.h`, `ib_verbs.h`, and `debugfs.h`. It uses firmware command mask constants from `roce_hsi.h`.

## Integration Points
Verbs QP lifecycle calls the QP debug helpers. Main driver lifecycle should call global and per-device debugfs registration/removal. CQ creation uses `rdev->cq_coalescing`, making debugfs coalescing writes affect later or active qplib CQ behavior depending on qplib consumption. Device info reads `rdev->stats` values that are updated across verbs resource lifecycles and pacing paths.

## Risks
- `bnxt_re_debugfs_add_pdev()` allocates `cc_config_params` but does not check for allocation failure before dereferencing it.
- CC debugfs files are created with mode `0400` while file operations include `.write`; that makes the write path unreachable unless permissions are changed elsewhere.
- Debugfs read/write paths access live driver state with limited locking; concurrent device removal must be ordered so dentries are removed before backing memory is freed.
- CQ coalescing updates mutate shared config without explicit locking.
- Bounds validation for CC values is mostly delegated to firmware/qplib, so invalid but syntactically parsed values may reach firmware.

## Test/Build Signals
Build validation requires `CONFIG_DEBUG_FS`-compatible kernel interfaces and qplib CC/CQ constants. Runtime checks include the presence of `/sys/kernel/debug/bnxt_re/<pdev>/info`, QP files appearing and disappearing with QP lifecycle, successful CC reads, and accepted/rejected CQ coalescing writes according to field bounds.
