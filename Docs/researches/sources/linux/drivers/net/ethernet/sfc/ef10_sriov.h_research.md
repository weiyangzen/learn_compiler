# Research: sources/linux/drivers/net/ethernet/sfc/ef10_sriov.h

## Purpose
Defines EF10 VF bookkeeping and declares EF10 SR-IOV, vswitching, vport, and vadaptor control APIs.

## Important APIs/Data Structures
- `struct ef10_vf` stores PF-owned VF state: live VF `efx`, assigned `pci_dev`, `vport_id`, assignment flag, MAC, and default VLAN.
- `EFX_EF10_NO_VLAN` represents absence of a VF default VLAN.
- `efx_ef10_sriov_wanted()` currently returns false inline.
- Declarations cover SR-IOV lifecycle, VF attribute setters/getters, vswitching probe/restore/remove, vport MAC changes, and vadaptor allocation/query/free.

## Control Flow
The only inline logic is `efx_ef10_sriov_wanted()`, which disables the "wanted" optimization by returning false. Other behavior is implemented in `ef10_sriov.c`.

## Dependencies
- Includes `net_driver.h` for `struct efx_nic`, Ethernet address types, and `struct ifla_vf_info`.
- Implementations rely on MCDI and PCI details in the C file.

## Integration Points
- Consumed by EF10 NIC-type code, main netdev operations, and channel allocation logic that checks SR-IOV resource constraints.
- Exposes vport/vadapter helpers to other EF10 code that needs PF/VF virtual switching setup.

## Risks
- `struct ef10_vf` fields are persistent control-plane state; changing layout or semantics affects reset and VF reconfiguration restore paths.
- The inline `sriov_wanted` result influences channel/RSS resource allocation decisions.

## Test/Build Signals
- Build success validates all declarations against EF10 implementation.
- SR-IOV functional testing exercises the struct fields through VF MAC/VLAN/link/spoof-check operations and PF reset.
