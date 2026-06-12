# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sriov.c

## Purpose
This file implements mlx5 PF-side SR-IOV lifecycle: enabling/disabling device VFs, coordinating eswitch state, programming VF MSI-X vector counts, restoring VF GUID policy, attaching/detaching existing PCI VFs, and exposing per-VF notifier chains.

## Important APIs/Data Structures
Public APIs include `mlx5_sriov_disable()`, `mlx5_core_sriov_configure()`, `mlx5_core_sriov_set_msix_vec_count()`, `mlx5_sriov_attach()`, `mlx5_sriov_detach()`, `mlx5_sriov_init()`, `mlx5_sriov_cleanup()`, `mlx5_sriov_blocking_notifier_register()`, and unregister. Internal helpers include `mlx5_device_enable_sriov()`, `mlx5_device_disable_sriov()`, and `sriov_restore_guids()`. State is stored in `dev->priv.sriov`, including `num_vfs`, `max_vfs`, `max_ec_vfs`, and per-VF contexts with notifier heads, GUIDs, policy, and enabled flag.

## Control Flow
Enable takes the devlink lock, enables eswitch SR-IOV, computes a default VF MSI-X vector count, notifies each VF before enable, enables HCA for each VF, programs MSI-X count, marks the VF enabled, and restores IB GUID/policy when needed. It then calls `pci_enable_sriov()`, unwinding device-level state if PCI enable fails. Disable first disables PCI SR-IOV, then under devlink lock notifies VFs, disables each HCA, disables eswitch SR-IOV, and waits for VF or EC VF firmware pages depending on unload versus user num-VF change. Init allocates per-VF contexts and notifier heads for PFs.

## Dependencies
The file depends on PCI SR-IOV APIs, mlx5 eswitch enable/disable, HCA enable/disable, IRQ MSI-X sizing helpers, vport context modification, page allocator counters, devlink locking, ECPF/EC-SRIOV helpers, and blocking notifier chains.

## Integration Points
PCI `sriov_configure` calls `mlx5_core_sriov_configure()`. VF drivers or PF submodules can register per-VF notifiers for enable/disable events. Page allocation and eswitch code are tied into VF teardown. `pci_iov_set_msix_vec_count` style paths call `mlx5_core_sriov_set_msix_vec_count()`.

## Risks
Partial VF enable failures are logged and the loop continues, so callers may see overall success with some VFs disabled. Disable waits differ for EC SR-IOV, ECPF, and unload paths; wrong conditions can timeout or skip needed page reclamation. Per-VF notifier registration validates against current `num_vfs`, not total allocated contexts, so callers must track VF lifetime.

## Test/Build Signals
Runtime tests should cover enabling zero/nonzero VFs, PCI enable failure unwind, VF MSI-X resizing, IB GUID restore, EC SR-IOV page-wait branching, attach to pre-enabled PCI VFs, detach during unload, and notifier register/unregister bounds.
