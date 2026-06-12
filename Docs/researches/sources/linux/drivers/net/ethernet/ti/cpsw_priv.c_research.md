# Research: sources/linux/drivers/net/ethernet/ti/cpsw_priv.c

## Purpose
`cpsw_priv.c` is the shared CPSW runtime library used by both front-end drivers. It implements interrupt control, TX/RX NAPI polling, CPDMA completion handling, VLAN encapsulation decoding, common hardware initialization, timestamp configuration, TX timeout recovery, CPDMA resource splitting, XDP queue/packet handling, traffic-control offloads, and QoS state restoration.

## Important APIs/Data Structures
- Global callback `int (*cpsw_slave_index)(struct cpsw_common *, struct cpsw_priv *)` lets front-end drivers define netdev-to-slave mapping.
- IRQ/NAPI exports: `cpsw_intr_enable`, `cpsw_intr_disable`, `cpsw_tx_interrupt`, `cpsw_rx_interrupt`, `cpsw_misc_interrupt`, `cpsw_tx_mq_poll`, `cpsw_rx_mq_poll`, and single-channel variants.
- DMA/XDP exports: `cpsw_tx_handler`, `cpsw_fill_rx_channels`, `cpsw_create_xdp_rxqs`, `cpsw_destroy_xdp_rxqs`, `cpsw_ndo_bpf`, `cpsw_run_xdp`, and `cpsw_xdp_tx_frame`.
- Hardware setup exports: `cpsw_init_common`, `cpsw_split_res`, `cpsw_need_resplit`, `cpsw_soft_reset`, and `cpsw_set_slave_mac`.
- QoS/timestamp exports: `cpsw_hwtstamp_get/set`, `cpsw_ndo_set_tx_maxrate`, `cpsw_ndo_setup_tc`, `cpsw_cbs_resume`, `cpsw_mqprio_resume`, and `cpsw_qos_clsflower_resume`.

## Control Flow
- `cpsw_init_common` reads CPSW version, selects register offsets for v1 or v2+ hardware, initializes each slave and its sliver object, creates ALE, creates the CPDMA controller, and creates CPTS.
- RX/TX interrupts mask wrapper interrupt enables, send CPDMA EOI, optionally disable IRQ lines for AM33xx ES1.0 quirk handling, and schedule NAPI.
- NAPI pollers process one or more CPDMA channels, complete NAPI when under budget, and re-enable wrapper IRQ bits and quirk-disabled IRQ lines.
- TX completion distinguishes XDP-frame handles from SKBs, returns XDP frames or timestamps/frees SKBs, wakes stopped queues, and updates netdev stats.
- `cpsw_fill_rx_channels` allocates page-pool pages per RX channel, stores `cpsw_meta_xdp`, maps DMA addresses, and submits idle descriptors.
- XDP execution runs the attached program, handles PASS/TX/REDIRECT/DROP/ABORTED, flushes redirects per packet because RX queues are shared across devices, and recycles pages on drop.
- TC setup dispatches CBS, MQPRIO, and flower block offloads; flower policers only support packet-rate policing of broadcast or multicast destination matches.

## Dependencies
- Depends on listed CPSW headers for common structs, ALE APIs, sliver APIs, and MAC packing.
- Uses external CPDMA and CPTS APIs for DMA queues, descriptors, channel stats/rates, and PTP timestamping.
- Uses Linux page-pool, XDP/BPF, runtime-PM, PHY, VLAN, netdev, TC flower, MQPRIO, and CBS APIs.

## Integration Points
- Both `cpsw.c` and `cpsw_new.c` set `cpsw_slave_index`, allocate `cpsw_common`, create the initial CPDMA channels, register these NAPI callbacks, and call `cpsw_init_common`.
- Front-end RX handlers call `cpsw_run_xdp` and `cpsw_rx_vlan_encap`.
- Ettool channel/ring changes call `cpsw_fill_rx_channels`, XDP RXQ create/destroy, and resource splitting helpers.
- ALE rate-limit controls are used to implement TC flower broadcast/multicast policers.
- CPTS support integrates with netdev timestamp ioctls, TX completion, and RX SKB processing.

## Risks
- `cpsw_slave_index` is global and must match the active driver model; wrong mapping corrupts PHY, timestamp, TC, and register operations.
- XDP metadata is stored near `struct xdp_frame` using `CPSW_XMETA_OFFSET`; insufficient headroom in external XDP frames causes `-EINVAL`.
- Shared RX page pools across slave netdevs require careful create/destroy ordering and per-packet redirect flushing.
- CPDMA channel rate limiting and NAPI budget splitting depend on current aggregate link speed; link changes must call `cpsw_need_resplit`.
- The `#else` CPTS stubs export symbols in swapped order in this source, which is suspicious and should be watched during non-CPTS builds.

## Test/Build Signals
- Build with and without `CONFIG_TI_CPTS`, XDP/BPF, TC flower, CBS, MQPRIO, and multiple queue support.
- Runtime tests should cover IRQ/NAPI under load, TX timeout recovery, XDP PASS/TX/REDIRECT/DROP, hardware timestamp set/get, CPDMA channel maxrate, CBS shaping, MQPRIO mappings, and flower packet-rate policers.
- Verify `cpsw_init_common` on v1 and v2+ hardware because register offset selection and descriptor memory differ.
