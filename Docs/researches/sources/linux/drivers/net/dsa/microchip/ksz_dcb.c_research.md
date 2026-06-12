# Research: sources/linux/drivers/net/dsa/microchip/ksz_dcb.c

## Purpose
`ksz_dcb.c` implements DSA DCB hooks for Microchip KSZ switches. It manages port default priority, global DSCP-to-internal-priority mapping, and apptrust selector enablement for PCP and DSCP priority sources across KSZ8, KSZ8463, KSZ88x3, KSZ87xx/8895, and KSZ9477-style devices.

## Important APIs/Data Structures
- Public DSA-facing functions: `ksz_port_get_default_prio()`, `ksz_port_set_default_prio()`, `ksz_port_get_dscp_prio()`, `ksz_port_add_dscp_prio()`, `ksz_port_del_dscp_prio()`, `ksz_port_set_apptrust()`, `ksz_port_get_apptrust()`, `ksz_dcb_init_port()`, and `ksz_dcb_init()`.
- `struct ksz_apptrust_map` maps a DCB selector (`DCB_APP_SEL_PCP` or `IEEE_8021QAZ_APP_SEL_DSCP`) to the chip-specific enable bit.
- Register-selection helpers choose the right default-priority register, DSCP map register, and apptrust register based on `is_ksz8()`, `ksz_is_ksz8463()`, `ksz_is_ksz88x3()`, `ksz_is_ksz87xx()`, and `ksz_is_8895_family()`.
- `ksz_supported_apptrust[]` defines the only valid selector order: PCP before DSCP.

## Control Flow
Initialization starts from `ksz_dcb_init()`, which enables predictable global DSCP remapping on non-KSZ8 chips and fills all DSCP entries using Linux DSCP/802.1Q helpers. Per-port setup calls `ksz_dcb_init_port()`, which sets the default priority to Best Effort and enables PCP apptrust by default.

Default priority get/set reads or updates a per-port register field. DSCP get reads the global map table, except on KSZ9477-style devices with remapping disabled where DSCP bits are interpreted directly. DSCP add writes a selected global entry after range checking against `dev->info->num_ipms`; DSCP delete restores the Best Effort mapping if the current entry matches the requested priority.

Apptrust set first validates that requested selectors are supported and in the fixed hardware priority order, then updates per-port source enable bits. Apptrust get reads the same bits back and returns selectors in the supported order.

## Dependencies
- Linux DSA DCB callbacks and selector constants.
- Linux DSCP and IEEE 802.1Q helpers for DSCP-to-traffic-type and traffic-type-to-queue/IPM mapping.
- Shared `ksz_common.h` register helpers and chip-family classifiers.
- Register constants local to this file for KSZ8/KSZ8463/KSZ88x3/KSZ8765 and KSZ9477 priority control.

## Integration Points
- `ksz_common.c` wires these functions into `ksz_switch_ops` through `.port_get_default_prio`, `.port_set_default_prio`, `.port_get_dscp_prio`, `.port_add_dscp_prio`, `.port_del_dscp_prio`, `.port_get_apptrust`, and `.port_set_apptrust`.
- `ksz_setup()` calls `ksz_dcb_init()` after MDIO/PTP setup and before switch start.
- `ksz_port_setup()` calls `ksz_dcb_init_port()` for each user port.
- Behavior depends on `dev->info->num_ipms` and `dev->info->num_tx_queues` populated by `ksz_switch_chips[]`.

## Risks
- The DSCP map is global even though APIs are per-port; concurrent or per-port user expectations may not match hardware behavior.
- `ksz_init_global_dscp_map()` writes every DSCP entry and currently does not stop the loop on a failed `ksz_set_global_dscp_entry()` call, so a register write error could be overwritten by a later successful write.
- Apptrust ordering is fixed by hardware and enforced strictly; user requests in the wrong order fail even if the same selector set is present.
- KSZ8 devices convert DSCP traffic type to queue because they lack an IPM-to-queue table; wrong queue counts produce wrong mapping or errors.
- Register addresses and field widths vary by family, so adding chips requires auditing all helper selection paths.

## Test/Build Signals
- Build with DSA DCB enabled should catch the DSA callback signatures declared in `ksz_dcb.h`.
- Runtime checks should exercise `dcb apptrust`, default priority get/set, DSCP add/delete/get, and boot-time initialization on both KSZ8 and KSZ9477-style devices.
- A useful hardware signal is that non-KSZ8 devices have DSCP remap enabled after setup and DSCP values map consistently with Linux `ietf_dscp_to_ieee8021q_tt()` expectations.
