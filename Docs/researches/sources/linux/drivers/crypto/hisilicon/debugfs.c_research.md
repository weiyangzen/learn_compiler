# Research: sources/linux/drivers/crypto/hisilicon/debugfs.c

## Purpose
Provides the reusable debugfs and register-dump infrastructure for HiSilicon queue-manager based accelerators. The file is not specific to HPRE, SEC, or ZIP logic; instead it gives `struct hisi_qm` instances a common command interface, state/usage views, debug counters, and snapshot/diff mechanisms for QM and accelerator registers.

## Important APIs/Data Structures
- `struct qm_dfx_item`, `struct qm_cmd_dump_item`: tables that map debugfs counter names and textual dump commands to offsets or handler functions.
- `qm_dfx_regs[]`, `qm_vf_dfx_regs[]`, `qm_diff_regs[]`: register definition tables used for normal dumps and “diff since init” snapshots.
- `qm_cmd_write_dump()`: parses commands like `sqc`, `cqc`, `sq`, `cq`, `eq`, and `aeq` and dispatches to the relevant dump helper.
- `hisi_qm_regs_dump()`, `hisi_qm_acc_diff_regs_dump()`, `hisi_qm_show_last_dfx_regs()`: exported helpers for current, changed, and last-seen register reporting.
- `hisi_qm_regs_debugfs_init()` / `hisi_qm_regs_debugfs_uninit()`: allocate and free the stored register snapshots for PF devices.
- `hisi_qm_debug_init()` / `hisi_qm_debug_regs_clear()`: exported setup/cleanup for the standard debugfs tree and associated register state.

## Control Flow
Accelerator drivers call `hisi_qm_regs_debugfs_init()` during probe-time debug setup to snapshot QM and accelerator register regions for later diffing. They then call `hisi_qm_debug_init()` after creating a debugfs root, which populates the standard `qm` directory, register dumps, command file, status file, selector files (`current_qm`, `current_q`, `clear_enable`), optional device usage reporting, and atomic debug counters.

At runtime, debugfs readers and writers first acquire debug access with `hisi_qm_get_dfx_access()` so they do not race suspended or resetting hardware. Command writes to `cmd` are parsed in `qm_cmd_write()`, then dispatched to dump helpers that read queue contexts or entries either from hardware mailboxes or from software shadow copies protected by `qm->qps_lock`. Diff dumps compare live register values against the stored baseline created at init time. Register-clear helpers reset selector and counter state when an accelerator uninitializes or resets.

## Dependencies
- `linux/hisi_acc_qm.h` and `qm_common.h` for `struct hisi_qm`, queue context structures, capability flags, mailbox helpers, and debug data fields.
- Linux debugfs, seq_file, PCI, locking, and MMIO access APIs.
- Accelerator drivers that provide their own `struct dfx_diff_registers` arrays and call the exported initialization/dump helpers.

## Integration Points
- Linked into `hisi_qm.o` via the parent Makefile, making its exported symbols available to HPRE and other HiSilicon accelerators.
- HPRE’s `hpre_main.c` calls `hisi_qm_regs_debugfs_init()`, `hisi_qm_debug_init()`, `hisi_qm_debug_regs_clear()`, and `hisi_qm_regs_debugfs_uninit()` directly.
- The generic debug command parser understands QM queue internals (`SQC`, `CQC`, `SQE`, `CQE`, `EQE`, `AEQE`) that any QM-based accelerator can reuse.

## Risks
- Most operations are PF-only or depend on live hardware access; calling them in the wrong device state can produce partial or unavailable output.
- The diff-register logic allocates per-region snapshots dynamically. If region definitions drift from actual hardware layout, dumps become misleading rather than obviously failing.
- Debugfs write paths allow changing queue selectors and read-clear behavior, so misuse can perturb observability or interfere with debugging of other functions/VFs.
- The command interface mixes mailbox-backed hardware reads with software shadow fallbacks; discrepancies between them may complicate triage.

## Test/Build Signals
- Build signals are successful export and linkage of the helper symbols into `hisi_qm.o`.
- Runtime signals include creation of the `qm` debugfs subtree, successful register dumps, and functioning command parsing via the `cmd` file.
- Error signals include `-EAGAIN` when the device is suspended/resetting, allocation failures during debug init, or invalid-parameter errors when queue indices exceed the current function’s queue range.
