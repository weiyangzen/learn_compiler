# Research: sources/linux/drivers/net/ethernet/sfc/ef100_sriov.h

## Purpose
Declares EF100 SR-IOV configuration and disable entry points for the SFC driver.

## Important APIs/Data Structures
- `efx_ef100_sriov_configure()` maps requested VF counts to EF100 enable/disable behavior.
- `efx_ef100_pci_sriov_disable()` exposes disable with a `force` argument for teardown paths.

## Control Flow
The header has no executable logic. It provides declarations consumed by EF100 PCI and NIC-type code.

## Dependencies
- Includes `net_driver.h` for `struct efx_nic` and boolean/kernel types.
- Implemented by `ef100_sriov.c`.

## Integration Points
- Used by EF100 NIC setup and the PCI SR-IOV configure path.
- Complements representor code declared elsewhere by providing the PCI VF control surface.

## Risks
- Any declaration mismatch with `ef100_sriov.c` would fail builds or miswire the SR-IOV callback.
- The force-disable API must remain restricted to teardown/recovery paths because it changes assigned-VF behavior.

## Test/Build Signals
- Build success verifies signature alignment.
- SR-IOV sysfs operations and module removal paths exercise both declared functions.
