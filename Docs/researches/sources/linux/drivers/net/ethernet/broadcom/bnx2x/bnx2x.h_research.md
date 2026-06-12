# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x.h

## Purpose

This is the central private header for the QLogic/Broadcom Everest `bnx2x` Ethernet driver. It defines the driver version contract, chip and queue topology macros, register access helpers, fast-path and slow-path state structures, feature flags, load/unload constants, and cross-file function declarations used by the rest of the `bnx2x` implementation.

## Important APIs/Data Structures

- `struct bnx2x` is the primary per-device state. It holds netdev/PCI handles, BAR mappings, queue arrays, slow-path rings, event queues, interrupt state, link state, management firmware state, statistics, CNIC/FCoE state, SR-IOV state, DCB/PTP configuration, VLAN bookkeeping, and firmware image/init data pointers.
- `struct bnx2x_fastpath` owns per-RX-queue NAPI state, status-block shortcuts, RX BD/CQE/SGE rings, TPA aggregation state, queue identifiers, producer/consumer indices, and per-queue allocation pooling.
- `struct bnx2x_fp_txdata` owns a TX queue's software buffer ring, hardware descriptor ring, doorbell producer, packet and BD producer/consumer indices, completion status-block pointer, queue index, parent fastpath, and ring size.
- `struct bnx2x_common`, `struct bnx2x_port`, `struct bnx2x_slowpath`, `struct bnx2x_sp_objs`, and `struct bnx2x_fp_stats` split chip-global, port/link, DMA slow-path, slow-path object, and per-queue statistics state.
- Macros such as `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `SHMEM_RD`, `SHMEM2_RD`, `DOORBELL_RELAXED`, `HW_CID`, and queue iteration helpers provide the common hardware and ring programming interface.
- Chip classification macros (`CHIP_IS_E1`, `CHIP_IS_E2`, `CHIP_IS_E3`, etc.) and mode macros (`IS_PF`, `IS_VF`, `IS_MF`, `CNIC_ENABLED`) gate many runtime paths.

## Control Flow

The header does not implement the main runtime flow, but it defines the state machine and iteration vocabulary used by that flow. Device load progresses through `BNX2X_STATE_OPENING_WAIT4_LOAD`, `BNX2X_STATE_OPENING_WAIT4_PORT`, and `BNX2X_STATE_OPEN`; unload moves through closing states back to `BNX2X_STATE_CLOSED` or error states. Queue loops use macros such as `for_each_eth_queue`, `for_each_rx_queue`, and `for_each_cos_in_tx_queue` to keep fast-path, CNIC, and FCoE queues in a consistent order. Ring movement is encoded through `NEXT_TX_IDX`, `NEXT_RX_IDX`, `NEXT_RCQ_IDX`, and related descriptor masks, which hide "next page" descriptors from ordinary producer/consumer advancement.

## Dependencies

- Pulls in Linux PCI, netdevice, DMA mapping, MDIO, PTP, timestamping, and type headers.
- Depends on `bnx2x_hsi.h`, `bnx2x_reg.h`, firmware definition headers, link management, slow-path, DCB, statistics, VF/PF, and CNIC interface headers.
- Many structures contain hardware-specific HSI types such as `eth_context`, `eth_rx_bd`, `eth_rx_cqe`, `eth_tx_*_bd`, `host_hc_status_block_*`, event-ring elements, statistics blocks, ramrod payloads, and shared-memory structures.
- Compile-time feature guards such as `CONFIG_DCB`, `CONFIG_BNX2X_SRIOV`, and `NETDEV_FCOE_WWNN` affect which fields or declarations are visible.

## Integration Points

- Provides the common state and helper macros consumed by `bnx2x_main.c`, `bnx2x_cmn.c`, link, stats, ethtool, DCB, slow-path, self-test, and optional SR-IOV files.
- Exposes netdev-facing functions such as MAC/VLAN updates, function initialization, DMAE operations, FLR cleanup helpers, NVRAM reads, ethtool setup, PTP initialization, and VLAN reconfiguration declarations.
- Bridges kernel networking concepts to hardware concepts: `net_device` queues map to fastpath structures, CIDs, status blocks, doorbells, RSS tables, and firmware ramrods.
- Bridges management firmware/shared memory with driver runtime through `SHMEM_*`, `MF_CFG_*`, driver flags, load/unload modes, and management-version helpers.

## Risks

- This header is highly shared; changing a macro or field layout can affect fast-path TX/RX, slow-path commands, interrupts, storage offload, SR-IOV, and management firmware interactions at once.
- Ring constants and `NEXT_*` macros encode hardware descriptor-page rules. Off-by-one mistakes can corrupt descriptor rings or cause firmware to read invalid descriptors.
- The `struct bnx2x` layout groups performance-sensitive fields at the beginning; careless reshuffling can affect cache behavior in TX and NAPI paths.
- Chip-generation conditionals are pervasive. A change that works for E2/E3 may break E1/E1H or VF mode if the relevant macro gate is missed.
- Many macros depend on a local variable named `bp`, so they are concise but easy to misuse outside established driver patterns.

## Test/Build Signals

- Build signal: all `bnx2x` objects should compile with this header under PF-only, SR-IOV, DCB, CNIC/FCoE, and PTP-relevant configurations.
- Runtime signal: successful probe/load, queue setup, interrupt delivery, link reporting, RSS setup, TX/RX traffic, MTU changes, and unload/reload exercise the major state and ring definitions.
- Hardware-variant signal: testing should cover representative E1x and E2/E3 paths, plus PF and VF builds when SR-IOV is enabled.
- Failure signal: descriptor-ring mistakes often show up as TX timeouts, RX stalls, bad CQE processing, firmware assertions, DMA mapping warnings, or recovery-state transitions.
