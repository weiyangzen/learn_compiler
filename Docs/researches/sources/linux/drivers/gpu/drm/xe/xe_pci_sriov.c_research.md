# Research: sources/linux/drivers/gpu/drm/xe/xe_pci_sriov.c

## Purpose
`xe_pci_sriov.c` implements the PCI SR-IOV configure callback for Xe PF devices, including VF provisioning, VF BAR sizing, PM lifetime management, resume-order device links, engine-activity accounting, and VF teardown.

## Important APIs/Data Structures
- `xe_pci_sriov_configure()` is the PCI `sriov_configure` callback.
- `xe_pci_sriov_get_vf_pdev()` resolves a 1-based VF id to a referenced `pci_dev`.
- `pf_enable_vfs()` provisions and enables VFs.
- `pf_disable_vfs()` disables VFs and reverses PF-side setup.
- Helpers handle VF reset, device links, GuC engine activity stats, VF LMEM BAR sizing, and PF enable guards.

## Control Flow
Configuration rejects non-PF devices, invalid counts, counts above `totalvfs`, and enabling while VFs already exist. It takes a runtime-PM guard, then either enables or disables. Enable waits for PF readiness, arms the PF guard, holds an extra runtime-PM reference for the lifetime of VFs, provisions VFs, optionally sizes the VF LMEM BAR on dGPU, calls `pci_enable_sriov()`, links VF devices to the PF for resume ordering, links sysfs, and enables engine activity stats. Failure unprovisions and drops PM/guard state. Disable turns off stats and sysfs links, calls `pci_disable_sriov()`, resets VFs, unprovisions, drops the long-lived PM reference, and disarms the guard.

## Dependencies
The file depends on Linux PCI IOV APIs, Xe SR-IOV PF provisioning/control/sysfs helpers, GuC engine activity, runtime PM helpers, BAR constants, Xe assertions, and SR-IOV logging.

## Integration Points
- Registered through `xe_pci.c` as `pci_driver.sriov_configure`.
- Coordinates with PF provisioning state and GuC-backed VF resources.
- Maintains PM behavior through `xe_pm_runtime_get_noresume()`/`xe_pm_runtime_put()`.
- Device links affect system resume ordering between PF and VF PCI devices.

## Risks
- PM reference balance is critical; VFs depend on the PF staying in D0.
- Partial enable failures must unwind provisioning, guards, and PM state correctly.
- VF BAR sizing failures are logged but non-fatal, which can leave reduced VF VRAM aperture behavior.
- Device link lookup can fail for unexpected PCI topology or timing.
- The callback assumes PF mode and total-VF accounting are already initialized.

## Test/Build Signals
- Build depends on `CONFIG_PCI_IOV` paths and SR-IOV helper declarations.
- Runtime signals include successful writes to PCI `sriov_numvfs`, PF logs, VF device enumeration, sysfs VF links, resume ordering, and disable cleanup.
- Engine-activity perf/telemetry counters provide secondary validation when VFs are enabled.
