# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_sriov.h

## Purpose
`ice_sriov.h` declares the SR-IOV interface used by the ICE driver and provides stub implementations when `CONFIG_PCI_IOV` is disabled. It centralizes VF resource constants, PCI polling constants, and public VF lifecycle/configuration prototypes.

## Important APIs/Data Structures
- Defines VF PCI transaction/status constants `VF_DEVICE_STATUS` and `VF_TRANS_PENDING_M`.
- Defines reset polling constants `ICE_PCI_CIAD_WAIT_COUNT` and `ICE_PCI_CIAD_WAIT_DELAY_US`.
- Defines VF resource constraints such as `ICE_MIN_QS_PER_VF`, `ICE_NONQ_VECS_VF`, medium/small/minimum MSI-X counts, and VF reset retry/sleep limits.
- Under `CONFIG_PCI_IOV`, declares VF lifecycle, netdev VF configuration, event handling, MSI-X sysfs, stats, and single-Tx-queue disable APIs.
- Without `CONFIG_PCI_IOV`, supplies inline no-op or `-EOPNOTSUPP` stubs so callers can compile without PCI SR-IOV support.

## Control Flow
- In SR-IOV builds, callers enter the real implementation through declared functions in `ice_sriov.c` and other VF support modules.
- In non-SR-IOV builds, control flow short-circuits at inline stubs: lifecycle/event functions do nothing, query/configuration functions return unsupported, and total MSI-X reports zero.

## Dependencies
- Includes `virt/fdir.h`, `ice_vf_lib.h`, and `virt/virtchnl.h` for VF, flow director, and virtchnl types.
- Uses kernel types such as `struct pci_dev`, `struct net_device`, `struct ifla_vf_info`, `struct ifla_vf_stats`, and `__be16`.
- Depends on build-time `CONFIG_PCI_IOV` to select real declarations versus stubs.

## Integration Points
- Included by PF, netdev, interrupt, reset, and VF management code that must compile with or without SR-IOV support.
- Exposes netdev `ndo_set_vf_*`/`ndo_get_vf_*` helper prototypes and PCI SR-IOV sysfs helper prototypes.
- The stub section is an integration boundary for kernels built without PCI IOV, allowing generic ICE code paths to call SR-IOV hooks safely.

## Risks
- Stub behavior must match caller expectations. Returning `-EOPNOTSUPP` is safe for configuration APIs, but no-op event functions can hide accidental calls in non-SR-IOV builds.
- Prototype drift between this header and real implementation will break SR-IOV builds; drift between real and stub signatures will break non-SR-IOV builds.
- Resource constants in the header shape allocation decisions in the implementation; changing them can alter VF queue/vector sizing and reset timing.
- The non-SR-IOV inline `ice_vf_lan_overflow_event` lacks `static inline` in the visible definition style, which may deserve build scrutiny depending on compiler/linkage context.

## Test/Build Signals
- Build should cover both `CONFIG_PCI_IOV=y` and `CONFIG_PCI_IOV=n`.
- SR-IOV builds should verify all declared functions link to implementations and match netdev/PCI callback signatures.
- Non-SR-IOV builds should confirm stubs compile cleanly and callers handle `-EOPNOTSUPP` or no-op behavior.
- Runtime testing for the real implementation should cover VF enable/disable, VF reset, VLAN/MAC/trust/spoof/link/bandwidth operations, stats, and MSI-X sizing.
