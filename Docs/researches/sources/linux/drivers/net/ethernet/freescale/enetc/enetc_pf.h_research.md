# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_pf.h

## Purpose
This header defines PF-specific shared state, capabilities, operations, and message APIs used by legacy and ENETC4 PF implementations and PF-side mailbox support.

## Important APIs and Data Structures
- `ENETC_PF_NUM_RINGS`, `ENETC_MAX_NUM_MAC_FLT`, and `ENETC_VLAN_HT_SIZE` define PF resource assumptions.
- `enum enetc_vf_flags` and `struct enetc_vf_state` track PF-controlled VF MAC state with a mutex.
- `struct enetc_port_caps` stores port capabilities such as number of VSIs/MSI-X/RX/TX BDRs and MAC filter entries.
- `struct enetc_pf_ops` abstracts revision-specific MAC, PCS, and PSFP hooks.
- `struct enetc_pf` is the main PF private object embedded behind `struct enetc_si`.
- `phylink_to_enetc_pf()` maps phylink config back to PF state.
- Message API declarations connect PF code to `enetc_msg.c`.

## Control Flow
The header has no direct flow. PF drivers allocate `struct enetc_pf` as SI private data, fill `ops`, and use its fields throughout probe, netdevice operations, filtering, phylink, MDIO, SR-IOV, and cleanup.

## Dependencies
- Includes `enetc.h` and Linux phylink definitions.
- Used by PF drivers, PF common code, MDIO PCI code, and mailbox code.

## Integration Points
- The legacy PF and ENETC4 PF both use `struct enetc_pf` but populate different operation callbacks.
- `enetc_msg.c` accesses `rxmsg`, `msg_task`, and VF counts declared here.
- `enetc_pf_common.c` uses common state for MAC setup, MDIO/phylink, RSS key, and VLAN hash filtering.

## Risks
- The same structure serves multiple hardware revisions, so fields may be meaningful only for one path.
- `ENETC_MAX_NUM_MAC_FLT` and fixed VF limits must match hardware and `enetc_hw.h`.
- `struct enetc_pf_ops` callbacks must be populated before common helpers that call them.

## Test and Build Signals
- Build validation covers all translation units including this header.
- Runtime issues show up as null callback dereferences, wrong VF state handling, incorrect resource counts, or phylink container misuse.
