# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cgx.h

## Purpose
Declares the public CGX/RPM MAC management interface for the RVU Admin Function driver, including register offsets, bit definitions, LMAC mode enums, link event types, and exported helper prototypes.

## Important APIs/Data Structures
- Register constants define CMR, RX/TX statistics, DMAC filter, mailbox scratch, FEC, loopback, pause, PFC, and PTP-related offsets and bits.
- `enum cgx_nix_stat_type` and `enum LMAC_TYPE` describe statistic direction and supported LMAC modes.
- `struct cgx_link_event` carries link user info plus CGX/LMAC IDs.
- `struct cgx_event_cb` registers link-change callbacks.
- Function prototypes cover CGX discovery, LMAC counts, PKIND, event callbacks, stats, RX/TX enable, MAC address filters, promiscuous mode, pause/PFC, loopback, link info, firmware data base, PTP, FEC, link mode, feature discovery, raw register access, and reset.

## Control Flow
The header provides callable contracts. AF/RVU code obtains a CGX pointer with `cgx_get_pdata()`, validates or selects an LMAC, and calls these APIs to configure MAC behavior or query state. Link-change notifications flow through `cgx_lmac_evh_register()` callbacks.

## Dependencies
Includes `mbox.h`, `cgx_fw_if.h`, and `rpm.h`, so it depends on mailbox structures, firmware command encodings, and RPM-specific MAC operations.

## Integration Points
`cgx.c` implements most prototypes. RVU AF code uses these APIs to bind NIX channels to physical MACs, manage link state, configure filters, expose ethtool/devlink features, and service mailbox requests from PF/VF drivers.

## Risks
- Register macros using `mac_ops->csr_offset` require call sites with a visible `mac_ops` variable, making misuse easy outside existing patterns.
- LMAC validity is the caller's responsibility for many APIs.
- Public raw read/write helpers can bypass higher-level validation if used carelessly.

## Test/Build Signals
Compile/link success confirms prototypes match implementations and users. Runtime signals include successful CGX/RPM probe, correct link-change callbacks, valid stats reads, and MAC filter operations through PF mailbox requests.
