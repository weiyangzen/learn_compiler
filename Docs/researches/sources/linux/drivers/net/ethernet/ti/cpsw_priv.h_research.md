# Research: sources/linux/drivers/net/ethernet/ti/cpsw_priv.h

## Purpose
`cpsw_priv.h` defines the shared private CPSW object model, register layouts, constants, logging macros, inline helpers, XDP metadata encoding, and cross-file function prototypes. It is the central contract between the legacy driver, switchdev driver, ALE/sliver helpers, ethtool support, and shared runtime implementation.

## Important APIs/Data Structures
- Register layout structs: `cpsw_wr_regs`, `cpsw_ss_regs`, and `cpsw_host_regs` describe wrapper, subsystem, and host-port registers.
- Platform/topology structs: `cpsw_slave_data`, `cpsw_platform_data`, `cpsw_slave`, `cpsw_vector`, `cpsw_common`, and `cpsw_priv`.
- `cpsw_common` owns global hardware state: device, platform data, NAPI, register bases, version, CPDMA controller, ALE, CPTS, IRQs, channels, page pools, bridge/switchdev state, and base MAC.
- `cpsw_priv` owns per-netdev state: MAC address, pause flags, MQPRIO/CBS state, timestamp flags, XDP attachment/RXQ info, emac port, TX minimum size, ALE policer cookies, and RX-mode work.
- Inline helpers include `slave_read/write`, `ndev_to_cpsw`, `napi_to_cpsw`, XDP handle tagging, and `CPSW_HEADROOM_NA`.
- Prototypes declare all shared functions implemented mostly in `cpsw_priv.c` and `cpsw_ethtool.c`.

## Control Flow
- This header has no standalone runtime flow, but its constants determine control flow in every implementation file.
- Version constants and register offsets drive `cpsw_init_common`, slave open, host-port init, timestamp setup, and switchdev VLAN/PVID programming.
- XDP handle tag helpers let TX completion distinguish SKB tokens from `xdp_frame` tokens.
- `cpsw_slave_index` is declared as an extern callback and must be set by the active front-end driver before shared helpers use it.

## Dependencies
- Includes `<net/xdp.h>`, `<uapi/linux/bpf.h>`, and `davinci_cpdma.h`.
- Refers to Linux netdev, NAPI, page_pool, PHY, CPTS, BPF, ethtool, TC, and timestamp structures via includes from consumers.
- References `struct cpsw_ale`, `struct cpts`, and `struct cpsw_sl` that are defined or declared in companion headers/modules.

## Integration Points
- Included by `cpsw.c`, `cpsw_new.c`, `cpsw_priv.c`, `cpsw_ethtool.c`, and `cpsw_switchdev.c`.
- Encodes the shared register constants that `cpsw_sl.c` complements for sliver-specific registers.
- `cpsw_common` links front-end netdevs to shared hardware resources and is the primary object passed across all helper layers.
- Ettool, XDP, TC, timestamp, and IRQ helpers use the prototypes here as their cross-file API.

## Risks
- Because this is a broad private header, unrelated modules can become tightly coupled to internal fields and make refactors risky.
- Many constants are hardware register offsets/bit layouts; incorrect edits can silently break hardware programming.
- XDP pointer tagging assumes token pointer alignment leaves bit 0 clear.
- `cpsw_priv` contains per-port offload state but is accessed by global shared code; missing `ndev` checks in loops can fail on disabled ports.

## Test/Build Signals
- A full CPSW build is needed to validate all prototypes and struct field users.
- Compile coverage should include legacy and switchdev drivers, optional CPTS, optional netpoll, XDP/BPF, and TC offloads.
- Static checks should focus on register offset users, `cpsw_slave_index` initialization before use, and XDP metadata/headroom assumptions.
