# Research: sources/linux/drivers/net/ethernet/sfc/ef10_sriov.c

## Purpose
Implements EF10 SR-IOV and virtual switching support, including VEB/vport/vadaptor MCDI setup, VF vport assignment, VF MAC/VLAN/spoof-check/link-state configuration, and PF/VF restore/removal flows.

## Important APIs/Data Structures
- `struct ef10_vf` state from the header tracks VF `efx`, PCI device, vport ID, assignment, MAC, and VLAN.
- Vswitch/vport helpers wrap MCDI commands such as `MC_CMD_VSWITCH_ALLOC`, `MC_CMD_VPORT_ALLOC`, `MC_CMD_EVB_PORT_ASSIGN`, and `MC_CMD_VADAPTOR_*`.
- Public lifecycle functions include `efx_ef10_vswitching_probe_pf()`, `efx_ef10_vswitching_remove_pf()`, `efx_ef10_sriov_configure()`, `efx_ef10_sriov_fini()`, and restore variants.
- VF policy APIs include `efx_ef10_sriov_set_vf_mac()`, `efx_ef10_sriov_set_vf_vlan()`, `efx_ef10_sriov_set_vf_spoofchk()`, `efx_ef10_sriov_set_vf_link_state()`, and `efx_ef10_sriov_get_vf_config()`.

## Control Flow
PF probing creates a VEB vswitch and PF vport when VFs exist, adds the PF MAC, and allocates a vadaptor. SR-IOV enable allocates one vport per VF with a random MAC and optional VLAN, assigns each vport to its VF, then enables PCI SR-IOV. Disable reverses this, respecting assigned VFs unless forced. VF MAC and VLAN changes detach a live VF if present, remove filters/vadaptors, unassign and rebuild vports as needed, then restore filters, reopen the VF, or schedule a reset on restore failure. Spoof-check and link-state operations translate netlink VF controls into MCDI privilege/link-state commands.

## Dependencies
- PCI and assignment helpers from `<linux/pci.h>`.
- Ethernet address helpers from `<linux/etherdevice.h>`.
- MCDI protocol definitions from `mcdi_pcol.h`.
- Common driver operations from `efx.h`, `nic.h`, and `net_driver.h`.

## Integration Points
- Called by the main PCI SR-IOV configure callback and EF10 NIC-type vswitching hooks.
- Interacts with live VF netdevices through `efx_net_stop()`, `efx_net_open()`, filter table operations, and reset scheduling.
- Updates PF netdev fixed features based on vadaptor query flags.
- Supports ethtool/netlink VF operations exposed through `net_device_ops`.

## Risks
- Live VF reconfiguration has many partial-restore paths; failures can leave a VF requiring reset or driver reload.
- Assigned VFs prevent full cleanup and may leave orphaned VF state until guests detach.
- MCDI output length checks are essential; short responses produce `-EIO`.
- VLAN changes rebuild vports, so MAC and EVB assignment rollback must stay correct.

## Test/Build Signals
- Build coverage requires EF10 MCDI command definitions and SR-IOV-enabled netdev operations.
- Runtime validation includes enabling/disabling VFs, assigning VFs to guests, changing VF MAC/VLAN/spoof-check/link-state, PF reset/restore with VFs, and checking `ip link show` VF config.
