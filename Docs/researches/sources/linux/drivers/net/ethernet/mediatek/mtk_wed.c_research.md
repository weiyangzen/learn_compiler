# Research: sources/linux/drivers/net/ethernet/mediatek/mtk_wed.c

## Purpose

`mtk_wed.c` implements MediaTek Wireless Ethernet Dispatch support for accelerating traffic between MediaTek Ethernet/PPE and WLAN DMA engines. It registers WED hardware instances, attaches WLAN devices, allocates TX/RX buffer managers and rings, configures WPDMA/WDMA/WED registers, handles resets, exposes WED operations to WLAN via `mtk_soc_wed_ops`, integrates tc/PPE offload, and manages WED flow enable/disable reference counts.

## Important APIs/Data Structures

- `hw_list[3]` and `hw_lock` track global WED hardware instances.
- `struct mtk_wed_soc_data` supplies version-specific register offsets, descriptor sizes, and reset masks for MT7622, MT7986, and MT7988-style hardware.
- `struct mtk_wed_hw` from `mtk_wed.h` is the per-hardware state, including regmaps, WDMA base, Ethernet pointer, attached WED device, WO firmware context, AMSDU buffers, IRQ, and version.
- Public functions include `mtk_wed_add_hw()`, `mtk_wed_exit()`, `mtk_wed_flow_add()`, `mtk_wed_flow_remove()`, `mtk_wed_fe_reset()`, and `mtk_wed_fe_reset_complete()`.
- WED ops registered in `mtk_wed_add_hw()` include attach/detach, ring setup, start/stop, DMA reset, register read/write, IRQ get/mask, PPE check, tc setup, RRO/IND ring setup, and MCU message update.

## Control Flow

Ethernet probe calls `mtk_wed_add_hw()` with the WED device node, Ethernet state, WDMA MMIO, WDMA physical address, and index. This locates the platform device/regmap/IRQ, creates `struct mtk_wed_hw`, selects SoC data from `eth->soc->version`, adds debugfs, stores it in `hw_list`, and publishes WED ops through RCU.

When WLAN attaches, `mtk_wed_attach()` assigns a free hardware instance, sets DMA masks, may switch Ethernet DMA device for coherent systems, allocates TX buffers, AMSDU buffers, RRO state, initializes early WED/WPDMA/WDMA mappings, and initializes WO firmware for RX-capable devices. WLAN then calls ring setup callbacks so WED can redirect WPDMA TX/RX/txfree rings through WED-owned rings. `mtk_wed_start()` allocates RX buffers if needed, initializes WED hardware, configures IRQ agents, enables external interrupts, configures RRO/WO, initializes AMSDU, enables DMA, and marks the device running.

Reset paths quiesce and reset WED TX DMA, WDMA RX/TX DMA, WPDMA drivers, TX free agent, buffer managers, route/RRO queues, prefetch/writeback blocks, and WO state. Detach deinitializes hardware, resets WDMA/WED/WO, frees TX/RX/RRO/AMSDU resources, restores DMA-device state, clears the WED device, and drops the module reference. tc setup routes WED ingress clsact flower blocks to `mtk_flow_offload_cmd()` with the WED/PPE index.

## Dependencies

The file depends on MediaTek public WED API headers, `mtk_eth_soc.h`, `mtk_wed.h`, `mtk_ppe.h`, and `mtk_wed_wo.h`. It uses platform/of/syscon/regmap, DMA mapping, reserved memory, PCI bus/domain information, debugfs, tc flower callbacks, RCU publication, and module references.

## Integration Points

- Main Ethernet code calls `mtk_wed_add_hw()` and `mtk_wed_exit()`.
- WLAN drivers interact through the RCU-published `mtk_soc_wed_ops` operations.
- PPE integration appears in `mtk_wed_ppe_check()`, which forwards unbound-rate-reached packets to `mtk_ppe_check_skb()`.
- tc integration uses WED-specific block callbacks and `mtk_flow_offload_cmd()` to program PPE entries for WED paths.
- WO firmware support is delegated to `mtk_wed_mcu_*` and `mtk_wed_wo_*` helpers outside the listed source set.

## Risks

- Hardware sequencing is complex and version-dependent; missing a poll, reset bit, or FIFO clear can leave DMA engines stuck.
- Resource allocation paths return early on failures but not all local allocations are unwound at every intermediate failure until attach-level cleanup runs; changes must preserve cleanup ordering.
- `hw_list` indexing assumes valid WED indexes and PCI domain constraints; invalid index use can address the wrong hardware instance.
- Flow reference counting in `mtk_wed_flow_add()`/`remove()` controls WLAN offload enablement and external interrupt masks; imbalance can leave offload enabled or disabled incorrectly.
- RX/RRO/WO paths are gated by capabilities and hardware version; tests must cover devices with and without RX capability and hardware RRO.

## Test/Build Signals

- Built into `mtk_eth.o` when `CONFIG_NET_MEDIATEK_SOC_WED` is enabled; `mtk_wed_ops.o` is also built for that config.
- WED debugfs is only added when `CONFIG_DEBUG_FS` includes `mtk_wed_debugfs.o`.
- Runtime signals include successful WLAN attach logs, ring setup, TX/RX traffic through WED, no WED/WDMA reset timeout errors, correct IRQ status handling, and clean detach.
- tc offload tests should verify WED flows call WLAN `offload_enable`/`offload_disable`, PPE stats update, and `TKID_WO_PYLD` masking follows `num_flows`.
