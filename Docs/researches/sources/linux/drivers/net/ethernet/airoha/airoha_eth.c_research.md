# Research: sources/linux/drivers/net/ethernet/airoha/airoha_eth.c

## Purpose
`airoha_eth.c` implements the platform Ethernet MAC/QDMA driver for Airoha SoCs. It initializes the front-end (FE) and QDMA hardware, manages RX/TX descriptor rings with page-pool backed receive buffers, registers one netdevice per enabled GDM port, integrates PPE/NPU forwarding hooks, supports DSA metadata handling, exposes ethtool statistics, and offloads selected traffic-control schedulers and policers to QDMA meters.

## Important APIs/data structures
- Register helpers `airoha_rr()`, `airoha_wr()`, and `airoha_rmw()` wrap `readl()`/`writel()` access and are reused through FE/QDMA macros from the included headers.
- QDMA interrupt state is managed by `struct airoha_irq_bank` and helpers `airoha_qdma_set_irqmask()`, `airoha_qdma_irq_enable()`, and `airoha_qdma_irq_disable()`.
- RX/TX queue state uses `struct airoha_queue`, `struct airoha_queue_entry`, `struct airoha_qdma_desc`, and `struct airoha_tx_irq_queue`.
- Per-port network state uses `struct airoha_gdm_port`, including netdevice, QDMA pointer, port id, stats, DSA metadata destinations, and QoS queue bitmap.
- Device-level state uses `struct airoha_eth`, including FE registers, resets, SoC data, QDMA instances, PPE pointer, dummy NAPI netdev, registered ports, and state bits.
- SoC variation is represented by `struct airoha_eth_soc_data` and operation callbacks for source-port and VIP-port mapping.
- Netdevice operations are in `airoha_netdev_ops`, ethtool operations are in `airoha_ethtool_ops`, and the platform driver is registered with `module_platform_driver(airoha_driver)`.

## Control flow
- Probe allocates `struct airoha_eth`, reads OF match data, configures a 32-bit DMA mask, maps the `fe` resource, gets FE/PDMA/QDMA and XSI reset controls, creates a dummy threaded NAPI netdev, initializes hardware, starts NAPI on each QDMA, allocates enabled child `airoha,eth-mac` GDM ports, and registers their netdevices.
- Hardware initialization asserts/deasserts resets, calls `airoha_fe_init()`, initializes every QDMA through `airoha_qdma_init()`, initializes PPE through `airoha_ppe_init()`, and sets the initialized state bit.
- FE initialization programs MAC checksum/drop behavior, VLAN TPID, VIP protocol patterns, PSE page/reservation settings, OQ mappings, fragment/assemble force-port settings, queue selection by CPU reason, IFC/VIP defaults, and multicast VLAN table clearing.
- QDMA initialization maps per-QDMA resources, requests IRQ banks, initializes RX queues, TX queues, TX completion IRQ queues, hardware-forward queues, QoS/metering defaults, IRQ masks, and global DMA configuration.
- RX queue fill allocates page-pool fragments, writes DMA descriptors, and advances the RX CPU index. RX NAPI consumes done descriptors, builds or extends skbs, decodes source GDM port from descriptor metadata, installs DSA metadata when needed, sets packet hash/PPE feedback, submits via GRO, frees bad fragments, and refills the ring.
- TX path selects a QDMA TX queue from skb queue mapping, extracts or removes MTK DSA tags when applicable, encodes channel/queue/front-port/checksum/TSO metadata, maps skb head/frags into descriptors, tracks completions in queue entries, stops subqueues on low space, and advances the TX CPU index.
- TX completion NAPI consumes hardware IRQ queue entries, validates ring/index, unmaps DMA, releases skbs, updates BQL, returns entries to the free list, clears completion length in hardware, and wakes all netdev TX queues sharing a hardware queue when enough descriptors are free.
- Netdev open enables TX queues, VIP/IFC for the port, DSA ingress tagging if needed, GDM frame length, QDMA DMA bits, user count, and forwarding to PPE or drop/port destinations. Stop disables TX, clears VIP/IFC, forwards to drop, and disables QDMA DMA plus cleans TX rings when the last user closes.
- Traffic-control setup handles ETS qdisc scheduling, HTB leaf queue allocation/rate limiting, ingress matchall police offload, and block offload dispatch to PPE flower setup.
- Remove stops NAPI, unregisters ports, frees DSA metadata, cleans hardware/PPE/QDMA resources, frees the dummy NAPI netdev, and clears platform driver data.

## Dependencies
- Includes Linux OF, OF net address, reserved-memory, platform-device, TCP, u64 stats, page-pool, packet classifier, metadata-destination, and PPP protocol definitions.
- Depends on local included headers `airoha_regs.h` and `airoha_eth.h` for register offsets, masks, structures, helper macros, QDMA dimensions, PPE declarations, and SoC constants.
- Uses kernel APIs for platform resources, reset controls, coherent DMA, page-pool allocation, NAPI, netdevice registration, DSA metadata, ethtool, traffic control offload, flow blocks, and u64 stats synchronization.
- Optional behavior depends on `CONFIG_NET_DSA` in `airoha_get_dsa_tag()` and on debug/stat/PPE features built through the sibling Kconfig/Makefile.

## Integration points
- OF matching binds compatible strings `"airoha,en7581-eth"` and `"airoha,an7583-eth"` to SoC-specific reset names, PPE count, version, and port-mapping callbacks.
- Child device-tree nodes compatible with `"airoha,eth-mac"` become individual netdevices through `airoha_alloc_gdm_port()` and `airoha_register_gdm_devices()`.
- PPE integration appears in MAC address update memory initialization, FE PSE reservations, RX CPU-reason handling, CPU-port selection, open-path forwarding, and TC flower block dispatch.
- DSA integration uses `netdev_uses_dsa()`, MTK tag decoding on TX, GDM ingress STAG control, and `metadata_dst` port info on RX.
- Traffic control integrates through `ndo_setup_tc` for ETS, HTB, ingress clsact block binding, flower pass-through to PPE, and matchall police meter programming.
- Ettool integrates through driver info, MAC stats, and RMON histogram reporting, all backed by FE GDM hardware counters.

## Risks
- RX scattered-frame assembly keeps partial skb state in the queue; malformed descriptor sequences or allocation failures must always release both page-pool pages and partial skb state.
- TX mapping uses `dma_map_single()` over skb head and fragment addresses; fragment handling relies on accessible skb frag virtual addresses and correct unmap cleanup on partial failure.
- Multiple netdevice TX queues can share one hardware QDMA TX queue, so wake/stop logic must avoid stalls and over-wakes across ports.
- QDMA interrupt masking is protected by per-bank spinlocks and readback flushing; missed reenable paths can stall RX/TX NAPI.
- Hardware meter programming uses polling loops and rate-to-token conversions; zero tick/unit or unsupported TC shapes return errors that userspace must handle.
- Probe creates and starts QDMA/NAPI before registering child netdevices; error unwind must keep metadata, NAPI, PPE, and QDMA cleanup balanced.
- SoC-specific source/VIP port mappings are hard-coded for EN7581/AN7583 and may reject unsupported `nbq` combinations.

## Test/build signals
- Build signals include successful compilation with `airoha_regs.h`/`airoha_eth.h`, `module_platform_driver()`, and `MODULE_DEVICE_TABLE(of, ...)`.
- Probe requires OF compatible match, named `fe`, `qdma0`, and `qdma1` resources, reset lines matching the selected SoC data, IRQs for QDMA banks, and enabled child `airoha,eth-mac` nodes.
- Runtime smoke tests should cover probe/remove, netdevice registration, open/stop of each GDM port, RX/TX traffic, checksum/TSO features, DSA and non-DSA modes, PPE-enabled forwarding, and MTU changes.
- Queue validation should cover RX refill under pressure, TX completion/BQL accounting, subqueue stop/wake when descriptors are scarce, and shared-QDMA multi-port traffic.
- TC validation should cover ETS replace/destroy/stats, HTB create/leaf allocation/delete/query/destroy, ingress matchall police replace/destroy, and rejection of unsupported actions or scheduler layouts.
- Ettool validation should read driver info, MAC stats, and RMON counters while traffic is running.
