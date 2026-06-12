# Research: sources/linux/drivers/crypto/hisilicon/hpre/hpre_main.c

## Purpose
Owns HPRE device management around the generic HiSilicon queue-manager core. This file handles PCI probing and removal, capability discovery, hardware initialization, error-mask programming, SVA/prefetch/clock-gating setup, module parameters, SR-IOV enablement, HPRE-specific debugfs, and registration of the HPRE device with the shared QM list that the crypto layer consumes.

## Important APIs/Data Structures
- `struct hpre` from `hpre.h`: wraps `struct hisi_qm` with HPRE debug state.
- `hpre_devices`: a `struct hisi_qm_list` whose `register_to_crypto` and `unregister_from_crypto` hooks are `hpre_algs_register()` and `hpre_algs_unregister()`.
- Capability tables: `hpre_basic_info[]` and `hpre_cap_query_info[]`, which map hardware registers into logical capability and error-mask records.
- `hpre_qm_init()`: initializes the QM half of the device, sets PF/VF role, stores capability tables, and advertises supported algorithms.
- `hpre_set_user_domain_and_cache()`: core hardware-init routine that configures user/cache domains, read channels, cluster init, PASID, SVA prefetch, and clock gating.
- `hpre_debugfs_init()` and its helpers: build HPRE-specific debugfs files on top of the common QM debugfs layer.
- `hpre_probe()` / `hpre_remove()`: full lifecycle entry points for PCI bring-up and teardown.

## Control Flow
Module init initializes the shared HPRE device list, creates the top-level `hisi_hpre` debugfs directory, and registers the PCI driver. On probe, the driver allocates `struct hpre`, runs `hpre_qm_init()` to configure `struct hisi_qm`, preloads capability registers, and records which algorithms the hardware claims to support. PF devices then run `hpre_pf_probe_init()`, which performs low-level hardware setup, device-error initialization, and snapshots “last known” debug registers.

After that, `hisi_qm_start()` activates the queue-manager, `hpre_debugfs_init()` builds the debug hierarchy, the QM is inserted into `hpre_devices`, and `hisi_qm_alg_register()` calls into `hpre_crypto.c` to register asymmetric algorithms. Optional UACCE registration and SR-IOV VF enablement follow, then PM hooks are armed.

Removal performs the reverse: PM teardown, waiting for tasks to finish, crypto unregistration, device-list removal, optional SR-IOV disablement, debugfs removal, QM stop, HPRE-specific probe uninit, and final QM uninit. Error handling and PCI AER integrate through `hpre_err_ini`, which supplies callbacks for hardware error enable/disable, abnormal-device detection, reset requirements, SVA prefetch reopen/close, and last-register dumps.

## Dependencies
- Linux PCI, ACPI, debugfs, PM runtime, topology, UACCE, and MMIO helper APIs.
- The shared HiSilicon queue-manager layer via `linux/hisi_acc_qm.h` and the linked `hisi_qm.o`.
- `hpre.h` for HPRE-specific structures, enums, SQE size, and crypto registration hooks.
- `hpre_crypto.c` for algorithm registration and queue-pair consumers.

## Integration Points
- Exposes `hpre_create_qp()` and `hpre_check_alg_support()` that the crypto layer uses to allocate QPs and decide which algorithms to register.
- Uses generic debugfs helpers from `sources/linux/drivers/crypto/hisilicon/debugfs.c` and then layers HPRE-specific files such as `rdclr_en`, cluster controls, `hpre_dfx`, and `cap_regs`.
- Connects HPRE into the QM framework through `hisi_qm_init()`, `hisi_qm_start()`, `hisi_qm_alg_register()`, SR-IOV helpers, PM hooks, and AER callbacks.
- Module parameters `uacce_mode`, `pf_q_num`, and `vfs_num` make this file the configuration choke point for queue allocation and userspace accelerator exposure.

## Risks
- Hardware initialization is highly sequenced: cache/user-domain writes, read-channel init, cluster init, DSM/MSI quirks, PASID, SVA prefetch, and clock gating all interact, especially across hardware versions.
- Capability-table values are used to size cluster loops, choose algorithms, and program error masks. If capability parsing is wrong, later code will behave incorrectly without obvious local failures.
- PF/VF behavior diverges in many places, including debugfs, error handling, and last-register snapshots; regressions often affect only one function type.
- Probe and reset paths touch many QM and HPRE subsystems. A small unwind mistake can leak resources or leave the device half-initialized.

## Test/Build Signals
- Build success requires ACPI, PCI, PM, UACCE, QM, and HPRE crypto symbols to resolve as a coherent module.
- Runtime signals include successful PCI probe, populated HPRE debugfs entries, algorithm registration through the crypto API, and optional UACCE/SR-IOV enablement when configured.
- Error-path validation should include capability-read failures, cluster-init timeouts, SVA-prefetch readiness timeouts, and AER-triggered reset handling.
- Debug signals such as `cap_regs`, `diff_regs`, `hpre_dfx` counters, and last-register dump output are the main observability hooks for this file’s bring-up and recovery logic.
