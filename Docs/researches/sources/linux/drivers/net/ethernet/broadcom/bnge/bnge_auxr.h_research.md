# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_auxr.h

## Purpose
This header defines the BNGE auxiliary RDMA interface shared between the Ethernet driver and an auxiliary RoCE driver. It describes MSI-X vector metadata, firmware-message containers, auxiliary registration state, capability flags, and lifecycle/API prototypes.

## Important APIs/Data Structures
- `struct bnge_msix_info` carries vector number, ring index, and doorbell offset.
- `struct bnge_fw_msg` carries firmware request, response, lengths, and timeout information.
- `struct bnge_auxr_info` stores the auxiliary driver's handle and requested MSI-X count.
- `struct bnge_auxr_dev` exposes netdevice, PCI device, BAR0, MSI-X array, doorbell sizing, chip/resource identity, enable state, and a serialization mutex.
- Capability flags include RoCE v1/v2 support and MSI-X allocation state.
- Prototypes expose auxiliary device lifecycle, registration, unregistration, and firmware-message sending.

## Control Flow
The header itself has no runtime flow. `bnge_auxr.c` uses these declarations to create an auxiliary device and exported service API; the BNGE core calls lifecycle helpers, while the RDMA auxiliary driver calls registration and firmware-message functions.

## Dependencies
- Depends on Linux auxiliary bus definitions.
- References BNGE, HWRM async event, netdevice, PCI, and MMIO types that are supplied by includers.
- Uses constants shared with the BNGE core for RoCE minimum resources and maximum MSI-X vectors.

## Integration Points
- Defines the contract between Ethernet and RDMA portions of the ThorUltra driver stack.
- Allows an auxiliary driver to consume BNGE-owned PCI, BAR, MSI-X, and firmware-command resources without being the PCI owner.
- Included by `bnge.h` so the central device structure can hold auxiliary state.

## Risks
- The structure layout is a cross-driver contract; incompatible changes can break an auxiliary RDMA module.
- The fixed `BNGE_MAX_ROCE_MSIX` array bounds vector sharing and must match resource checks.
- Shared state fields such as `en_state` and doorbell sizes are snapshots from BNGE core state and can become stale if updated without synchronization.

## Test/Build Signals
- Compile-time coverage includes both BNGE Ethernet and auxiliary RDMA code using the same declarations.
- Runtime validation includes successful auxiliary registration, correct MSI-X count reporting, firmware message exchange, and cleanup without use-after-free of `bnge_auxr_dev`.
