# Research: sources/linux/drivers/net/ethernet/sfc/ef100_sriov.c

## Purpose
Provides EF100 PCI SR-IOV enable/disable/configure handling and VF representor setup/teardown when MAE/group support is available.

## Important APIs/Data Structures
- `efx_ef100_sriov_configure()` is the public SR-IOV configuration entry point.
- `efx_ef100_pci_sriov_disable()` disables VFs, optionally forcing teardown when VFs are assigned.
- Internal `efx_ef100_pci_sriov_enable()` sets `efx->vf_count`, calls `pci_enable_sriov()`, and creates VF representors.
- Uses `struct ef100_nic_data` for `grp_mae` capability and `struct efx_rep` for representor list cleanup.

## Control Flow
Enabling records the requested VF count, enables PCI SR-IOV, and, if the NIC has MAE group support, creates one VF representor per VF. On representor creation failure, it destroys previously created representors, disables SR-IOV, clears `vf_count`, and reports an error. Disabling refuses to proceed when VFs are assigned unless forced, finalizes representors, disables PCI SR-IOV when possible, and returns status. The public configure hook maps zero VFs to disable and nonzero VFs to enable.

## Dependencies
- PCI SR-IOV helpers `pci_enable_sriov()`, `pci_disable_sriov()`, and `pci_vfs_assigned()`.
- EF100 NIC data from `ef100_nic.h`.
- EF100 representor helpers from `ef100_rep.h`.

## Integration Points
- Invoked from the PCI SR-IOV configure callback in the main driver for EF100 devices.
- Coordinates with representor lifecycle managed on `efx->vf_reps`.
- Depends on MAE/group capability to decide whether VF representors should exist.

## Risks
- `vf_count` must be restored on every failure path or later cleanup will target the wrong number of VFs.
- Assigned VFs prevent a normal disable; force mode intentionally leaves PCI SR-IOV enabled when devices are assigned.
- Representor creation failure must unwind all previous representors to avoid stale netdevices or devlink ports.

## Test/Build Signals
- Build coverage needs `CONFIG_SFC_SRIOV` paths and representor helpers.
- Runtime signals include successful writes to `sriov_numvfs`, representor netdevice creation, assigned-VF disable returning `-EBUSY`, and cleanup logs on enable failure.
