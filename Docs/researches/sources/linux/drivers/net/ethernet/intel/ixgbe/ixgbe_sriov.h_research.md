# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_sriov.h

## Purpose
`ixgbe_sriov.h` declares the ixgbe SR-IOV PF management interface and VF-count limits. It exposes helpers for VF mailbox processing, VF configuration through netdev operations, VF link/rate/spoof/trust controls, SR-IOV enable/disable, PCI SR-IOV configuration, and VM VLAN insertion register programming.

## Important APIs and Data Structures
- `IXGBE_MAX_VFS_DRV_LIMIT`, `IXGBE_MAX_VFS_1TC`, `IXGBE_MAX_VFS_4TC`, and `IXGBE_MAX_VFS_8TC` encode VF limits based on hardware functions and traffic-class resource sharing.
- Public functions include multicast restore, MDD checking, mailbox task processing, VF PCI configuration events, ping/set-all helpers, all major `ndo_set_vf_*` hooks, `ixgbe_ndo_get_vf_config`, VF rate-limit check, VF link-state application, SR-IOV enable/disable, and PCI SR-IOV configure.
- `ixgbe_set_vmvir` is an inline helper that writes `IXGBE_VMVIR(vf)` from VLAN ID, QoS, and `IXGBE_VMVIR_VLANA_DEFAULT`.

## Control Flow
The header has no standalone control flow. It defines the callable surface used by the main driver, PCI SR-IOV sysfs path, netdevice VF operations, and service task. `ixgbe_set_vmvir` performs a direct register write through `IXGBE_WRITE_REG`.

## Dependencies
The declarations depend on `struct ixgbe_adapter`, `struct pci_dev`, `struct net_device`, `struct ifla_vf_info`, `struct ixgbe_hw`, VLAN priority constants, and ixgbe register macros supplied by surrounding driver headers. Several declarations are conditional on `CONFIG_PCI_IOV`.

## Integration Points
`ixgbe_sriov.c` implements these declarations. Main probe/remove, reset, service, and netdev operation tables consume them. `ixgbe_set_vmvir` is shared with the implementation and any path that needs to program PF-assigned VF VLAN insertion.

## Risks
- VF limit constants must stay aligned with hardware queue/pool allocation rules in `ixgbe_sriov.c`.
- Conditional prototypes under `CONFIG_PCI_IOV` require callers to match configuration guards.
- The inline `ixgbe_set_vmvir` assumes valid VF index, VLAN, and QoS inputs; validation must happen before calling it.

## Test and Build Signals
Build both with and without `CONFIG_PCI_IOV` to catch missing guards. Runtime signals include successful PCI SR-IOV configure callbacks, netlink VF configuration commands, correct VMVIR VLAN insertion behavior, and VF limit enforcement under 1, 4, and 8 traffic-class configurations.
