# Research: sources/linux/drivers/net/ethernet/broadcom/bnx2.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_93eb9cb6e6fb_0001: lines 1-5628
- chunk_a86f843e26d6_0002: lines 5629-7465

## Synthesized Findings

### chunk_93eb9cb6e6fb_0001 lines 1-5628

# Chunk Research: chunk_93eb9cb6e6fb_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2.h`
Line range: 1-5628

## Scope

This chunk is the first 5,628 lines of the Broadcom/QLogic `bnx2` Ethernet driver header. It is not executable C logic; it is the hardware ABI layer for the driver. It defines DMA descriptor layouts, status/statistics structures shared with hardware/firmware, L2 context offsets, and a large register/bitfield namespace generated from RTL. The implementation that consumes this API is expected to live in later source files such as the `bnx2` C driver and possibly later chunks of this header.

## APIs And Exports

The visible API surface is a set of C structs and preprocessor constants:

- Header guard: `BNX2_H`.
- DMA descriptor structs:
  - `struct bnx2_tx_bd` exposes transmit buffer descriptor fields: high/low DMA address, MSS/byte count, VLAN tag, and flag bits for checksum offload, VLAN tagging, coalescing, CRC suppression, start/end markers, software option flags, SNAP, and LSO.
  - `struct bnx2_rx_bd` exposes receive buffer descriptor fields: high/low DMA address, buffer length, and flags for nopush, dummy, start, and end.
  - `BNX2_RX_ALIGN` sets receive buffer alignment to 16 bytes.
- Status block structs:
  - `struct status_block` exposes attention bits, acknowledged attention bits, TX quick consumer indexes, RX quick consumer indexes, completion producer index, command consumer index, status index, block number, and padding/unused fields.
  - `struct status_block_msix` is the compact MSI-X status-block variant with one TX quick consumer index, one RX quick consumer index, completion/command indexes, status index, and block number.
  - `BNX2_SBLK_MSIX_ALIGN_SIZE` sets MSI-X status block alignment to 128 bytes.
- `struct statistics_block` exports host-readable counters for octets, bad octets, unicast/multicast/broadcast packets, MAC errors, collision classes, packet-size buckets, flow-control frames/events, receive filter/rule/FTQ/MBUF drops, generic firmware stats, and `FwRxDrop`.
- `struct l2_fhdr` exports the L2 receive frame header with status/error flags, RSS hash, packet length, VLAN tag, and IP/TCP/UDP checksum fields. `BNX2_RX_OFFSET` derives the receive payload offset as `sizeof(struct l2_fhdr) + 2`.
- L2 context and L2 BD-chain context macros define register/context offsets and encoded status-block ids:
  - `BNX2_L2CTX_*` covers L2 context type, command type, TX host indexes/sequences, hardware BD addresses, and XI variant offsets.
  - `BNX2_L2CTX_L5_STATUSB_NUM(sb_id)` and `BNX2_L2CTX_L2_STATUSB_NUM(sb_id)` encode nonzero status block ids by adding 7 and shifting into L5/L2 status block fields.
- Register groups exported in this chunk include:
  - PCI config/GRC windows/MSI/MSI-X/PCIe capability registers: `BNX2_PCICFG_*`, `BNX2_PCI_*`, `BNX2_MSIX_*`.
  - Misc/reset/clock/SPIO/SMBus/parity/BIST/OTP/PLL/general hardware control registers: `BNX2_MISC_*`.
  - NVM/flash/EEPROM register interface: `BNX2_NVM_*`.
  - DMA engine configuration, arbitration, tag RAM, channel status, and fuse registers: `BNX2_DMA_*`.
  - Context memory/cache/lock/CAM registers: `BNX2_CTX_*`.
  - Ethernet MAC mode/status/filter/statistics/debug/MDIO registers: `BNX2_EMAC_*`.
  - Receive processor/rule checker/ACPI pattern/RPM debug registers: `BNX2_RPM_*`.
  - RSS lookup registers: `BNX2_RLUP_*`.
  - Receive buffer pool registers and MTU-derived watermarks: `BNX2_RBUF_*`.
  - RV2P processor and queue registers: `BNX2_RV2P_*`.
  - Message queue mapping and memory access registers: `BNX2_MQ_*`.
  - TX scheduler, TX BD reader/cache, TX DMA, and host-coalescing registers: `BNX2_TSCH_*`, `BNX2_TBDR_*`, `BNX2_TBDC_*`, `BNX2_TDMA_*`, `BNX2_HC_*`.

The macros are designed as direct inputs to memory-mapped IO operations. They encode absolute register offsets, masks, shifts, enumerated values, and precomputed default values such as `BNX2_MQ_MAP_L2_3_DEFAULT`.

## Control Flow Encoded By The Chunk

There are no functions or callable control-flow constructs in this range. Operational flow is implicit in command/status bit definitions:

- Device setup and reset flow is represented by `BNX2_PCICFG_MISC_CONFIG_*`, `BNX2_MISC_COMMAND_*`, and `BNX2_MISC_ENABLE_{STATUS,SET,CLR}_BITS_*`, which gate global blocks such as TX scheduler, TX/RX DMA, EMAC, host coalescing, context, mailbox, management processor, timer, and RV2P units.
- Interrupt acknowledgement and masking are represented by `BNX2_PCICFG_INT_ACK_CMD_*`, status blocks, MSI/MSI-X table/PBA offsets, `BNX2_HC_COMMAND_*`, `BNX2_HC_CONFIG_*`, `BNX2_HC_COALESCE_NOW_*`, and per-status-block coalescing/timer registers.
- NVM access flow is represented by `BNX2_NVM_COMMAND_*`, status FSM values, write/read/address registers, arbitration request/grant bits, access-enable bits, write-enable/write-disable commands, flash-size/vendor fields, and reconfiguration completion.
- DMA flow is represented by `BNX2_DMA_COMMAND_ENABLE`, DMA byte/word swap configuration, maximum payload/read request size controls, read/write master settings, arbitration mode/timers, tag RAM validity, and channel status registers.
- Context-cache flow is represented by context lock request/grant/status bits, lock types/modes, context read/write request bits, page-table setup, cache flush/status, CAM reset/invalidate/search/read/write, and error/status registers.
- MAC/link/MDIO flow is represented by EMAC reset, port mode, forced link, SerDes mode, link status/change/autoneg bits, attention-enable bits, MDIO command/status/mode fields, and RX/TX MAC debug states.
- Receive classification flow is represented by RPM sort-user enable fields, VLAN filters, IPv6 programmable extension fields, repeated rule-checker control/value-mask pairs, default rule classing, and ACPI pattern programming.
- Receive-buffer flow is represented by RBUF free/init/alloc/free/select requests and formulas for XOFF/XON/drop/keep thresholds from MTU.
- TX path flow is represented by TX BD reader command/status/config bits, TX BD cache CAM opcodes, and TX DMA command/status/config/producer/consumer/error registers.
- Host-coalescing flow is represented by base status/statistics DMA addresses, quick-consumer/completion trips, per-class tick timers, periodic/statistic collection ticks, statistic selector multiplexers, MSI state visibility, forced interrupt bits, and per-status-block repeated configuration blocks.

## State And Data Model

The chunk exposes several kinds of state:

- Host memory state shared with hardware:
  - TX and RX BDs are DMA-visible descriptors.
  - Status blocks are DMA-written by hardware/firmware and read by the driver to find consumer/producer progress.
  - `statistics_block` is a hardware/firmware statistics snapshot target.
  - `l2_fhdr` is prepended/associated with received packets and carries parse status, errors, RSS hash, packet length, VLAN tag, and checksums.
- Hardware block state:
  - Enable/disable, abort, reset, parity, clock, power, and attention state for major internal engines.
  - PCI/PCI-X/PCIe config state, BAR/expansion ROM sizing, MSI/MSI-X addresses/masks/PBA, and GRC window state.
  - NVM/OTP/FUSE state for flash/EEPROM and one-time programmable data.
  - DMA state, including endian conversion, transaction sizing, arbitration, channel status, and tag RAM tracking.
  - Context cache and CAM state for connection/context memory.
  - EMAC state for link, MAC filtering, flow control, MDIO, RX/TX statistics, and debug FSMs.
  - RPM/RLUP/RBUF/RV2P/MQ/TBDR/TBDC/TDMA/HC states for receive parsing, RSS, receive buffers, firmware processors, queues, TX descriptor handling, TX DMA, and interrupt/statistics coalescing.
- Compile-time layout state:
  - `__BIG_ENDIAN` and `__LITTLE_ENDIAN` change field ordering inside `status_block`, `status_block_msix`, and `l2_fhdr`.
  - TE/XI-suffixed macro variants encode hardware-generation differences with overlapping bit positions and meanings.

Several macros compute values from runtime inputs:

- `BNX2_L2CTX_L5_STATUSB_NUM(sb_id)` and `BNX2_L2CTX_L2_STATUSB_NUM(sb_id)` encode status-block ids only when the id is greater than zero.
- `BNX2_RBUF_CONFIG_*_VAL(mtu)`, `BNX2_RBUF_CONFIG2_*_VAL(mtu)`, and `BNX2_RBUF_CONFIG3_*_VAL(mtu)` derive receive buffer watermarks from MTU.
- `BNX2_HC_SB_CONFIG_SIZE` and the visible `BNX2_HC_*_OFF` macros derive offsets into repeated HC status-block configuration regions.

## Dependencies And Integration Points

This header depends on Linux kernel integer typedefs such as `u8`, `u16`, and `u32`, and on compiler/architecture endian defines. The header itself does not include those typedefs in this chunk, so includers must arrange the normal kernel include context.

The constants are intended to be consumed by driver code that performs MMIO reads/writes, DMA mapping, ring setup, interrupt acknowledgement, status polling, NVM operations, MDIO transactions, link configuration, statistics collection, and firmware/microcontroller setup. The actual access helpers are not visible in this chunk; they likely appear later in this header or in the corresponding C implementation.

Firmware and hardware dependencies are strong:

- The opening comment says hardware data structures and register definitions are generated from RTL and should not be modified manually.
- Many fields have TE and XI variants, indicating that consumer code must branch on chip family/revision before selecting bit encodings.
- Structures are part of the hardware ABI, so field order and size must match firmware/hardware expectations exactly.

## Risks And Edge Cases

- Endianness-sensitive structs are a major correctness risk. `status_block`, `status_block_msix`, and `l2_fhdr` use different field orderings under `__BIG_ENDIAN` and `__LITTLE_ENDIAN`; missing or incorrect endian defines would make the structs incomplete or incorrectly laid out.
- Several macros use `1L`, `0xffffffffL`, and `1UL` mixed with 32-bit register values. Kernel build targets generally tolerate this, but careless arithmetic or sign extension in consuming code could matter if values are cast or compared unexpectedly.
- TE/XI macro variants often share names with only suffix differences and sometimes overlap bit positions with different meanings. Incorrect chip-family selection can enable the wrong hardware behavior.
- Repeated generated definitions create high typo risk in consumers. Examples include many numbered `BNX2_RPM_RC_CNTL_*`, `BNX2_HC_SB_CONFIG_*`, and statistic selector macros.
- MTU-derived RBUF formulas assume a meaningful MTU around or above 1500. Passing unusually small MTUs could underflow the arithmetic before masking into hardware fields.
- Register definitions include reset, power, NVM write, OTP, fuse, parity, and debug controls. Any consumer bug can cause device reset, persistent configuration damage, or hard-to-debug hardware state.
- The chunk contains generated hardware constants, not validation logic. Bounds checking for status block id, MTU, ring indexes, DMA addresses, and register operation ordering must be in consumer code.

## Unresolved Cross-Chunk References

- The header continues beyond line 5628. This chunk ends inside the host-coalescing (`BNX2_HC_*`) derived-offset block at `BNX2_HC_TX_TICKS_OFF`; the next lines define additional HC offsets (`BNX2_HC_RX_QUICK_CONS_TRIP_OFF`, `BNX2_HC_RX_TICKS_OFF`) and then start `txp_reg`.
- Access helpers such as MMIO read/write macros, driver private structs, chip identification helpers, firmware file structs, shared-memory mailbox definitions, and PHY/link flags are not in this chunk according to the later file outline and must be covered by subsequent chunks.
- Consumers of `struct bnx2_tx_bd`, `struct bnx2_rx_bd`, status blocks, statistics blocks, and `l2_fhdr` are not visible here. Ring management, interrupt handling, receive processing, checksum/RSS interpretation, and stats accumulation need cross-reference to the C implementation.
- The meaning of TE versus XI variants and when each applies is only encoded by suffix in this chunk. Chip-revision selection logic is expected later.
- The complete HC repeated status-block API is split across the chunk boundary. Any merged report should reconcile the partial offset macros here with the continuation immediately after line 5628.



### chunk_a86f843e26d6_0002 lines 5629-7465

# Chunk Research: chunk_a86f843e26d6_0002

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2.h`
Line range: 5629-7465

## Scope Summary

This chunk is the tail of `bnx2.h`. It finishes the hardware register map for several on-chip processors, defines PHY/shared-memory constants, describes software ring and adapter state, and declares firmware file layout structures used by `bnx2.c` to validate and load external firmware blobs. It ends with shared-memory mailbox definitions and the header guard close.

## APIs And Macros

- Lines 5629-5963 define register offsets and bit fields for TXP, TPAT, and RXP processor blocks. Each block has the same CPU-control vocabulary: `*_CPU_MODE`, `*_CPU_STATE`, `*_CPU_EVENT_MASK`, program counter, instruction/data access, interrupt, breakpoint, debug-vector, last-branch, register-file, fast-transfer queue command/control, and scratch regions. RXP additionally exposes PFE controls, CFTQ/FTQ queues, RSS scratch table location, and RSS table size.
- Lines 5970-6253 define COM and CP processor blocks, checksum error registers, queue controls, scratch bases, and firmware scratch offsets such as `BNX2_FW_RX_LOW_LATENCY`, `BNX2_FW_RX_DROP_COUNT`, and `BNX2_FW_MAX_ISCSI_CONN`.
- Lines 6259-6405 define MCP control, attention, heartbeat, watchdog, access-lock, mailbox, doorbell, CPU debug/control, MCP queue, ROM/scratch bases, and chip-specific MCP state addresses. These are read by diagnostics and firmware synchronization paths in `bnx2.c`.
- Lines 6407-6415 define the shared-memory header signature and address slots rooted at `BNX2_MCP_SCRATCH`.
- Lines 6417-6535 define multicast hash count, PHY identity helpers, Broadcom SerDes/MII register pages and bit fields, and Ethernet frame-size limits.
- Lines 6537-6617 define RX copy threshold, default misc-enable mask, unicast filter bounds, DMA channel counts, page-size-limited ring sizes, descriptor count/ring index helpers, context-ID address transforms, and fixed TX/RX CID assignments.
- Lines 6623-6647 declare software descriptor wrappers: `struct bnx2_sw_bd`, `struct bnx2_sw_pg`, and `struct bnx2_sw_tx_bd`.
- Lines 6631-6634 define `get_l2_fhdr(u8 *data)`, an inline helper that aligns the RX data buffer to `BNX2_RX_ALIGN`, skips `NET_SKB_PAD`, and returns the firmware L2 header pointer.
- Lines 6649-6653 define allocation-size macros for software and hardware descriptor rings.
- Lines 6655-6685 define NVRAM/flash page geometry and timeout constants for several flash types.
- Lines 6688-6710 define flash strapping masks and `struct flash_spec`, including flags `BNX2_NV_BUFFERED`, `BNX2_NV_TRANSLATE`, and `BNX2_NV_WREN`.
- Lines 6712-6726 define MSI-X vector limits and `struct bnx2_irq`.
- Lines 6728-6783 define `struct bnx2_tx_ring_info`, `struct bnx2_rx_ring_info`, and `struct bnx2_napi`, tying per-NAPI status blocks, hardware consumer pointers, RX/TX software rings, descriptor rings, and DMA mappings together.
- Lines 6785-7004 define the central `struct bnx2` adapter state. Visible fields cover MMIO view, netdev/PCI handles, interrupt semaphore, feature flags, NAPI array, RX/TX sizing, optional CNIC hooks, timer/reset work, PHY locks and flags, MII/link state, chip identity helpers, firmware mailbox sequences, coalescing parameters, DMA-backed status/stat/context blocks, link settings, shared-memory base, firmware version, PCI capability offsets, flash info, IRQ table, ring counts, LED state, optional CNIC data, and cached firmware pointers.
- Lines 7006-7013 define raw MMIO access macros `BNX2_RD`, `BNX2_WR`, and `BNX2_WR16` against `bp->regview`.
- Lines 7015-7032 define `struct cpu_reg`, a table format for CPU loader code to know each processor's mode/state/register/scratch/MIPS-view addresses.
- Lines 7034-7063 define big-endian firmware file headers for MIPS and RV2P firmware blobs.
- Lines 7065-7070 define RV2P fixup index/page-size values and RV2P processor IDs.
- Lines 7073-7455 define firmware-driver mailbox timing, driver message codes, firmware ack/status bits, link status encoding, pulse mailbox, set-link argument bits, device/shared/port feature offsets, boot-agent/WOL/VLAN/iSCSI fields, bootcode reset/state/condition/debug constants, firmware capability flags, remote PHY status offsets, and host-view shared-memory base.
- Lines 7457-7463 define `DP_SHMEM_LINE(bp, offset)`, a diagnostic macro that logs four adjacent shared-memory words using `bnx2_shmem_rd()`.

## Control Flow Visible In This Chunk

This header does not implement top-level runtime functions, but it defines the control contracts used by the driver implementation:

- Descriptor producer/consumer control is encoded by `BNX2_NEXT_TX_BD`, `BNX2_NEXT_RX_BD`, and the ring index macros. The "next" macros skip one descriptor at the page boundary so the hardware/software ring layout can reserve or avoid boundary entries. The RX ring index macros depend on an in-scope variable named `bp`, so they are only safe in functions that use that conventional adapter pointer.
- Firmware loading control is data-driven through `struct cpu_reg`, `struct bnx2_mips_fw_file`, and `struct bnx2_rv2p_fw_file`. `bnx2.c` validates firmware sections, loads RV2P processors, halts each MIPS-like CPU, writes text/data/rodata to scratch offsets derived from `spad_base` and `mips_view_base`, sets the program counter, and releases halt.
- Firmware/driver synchronization control is represented by `BNX2_DRV_MB`, `BNX2_FW_MB`, message-code/data/sequence masks, ack timeout constants, and status masks. `bnx2_fw_sync()` increments `bp->fw_wr_seq`, writes the driver mailbox, polls firmware ack bits, and on timeout rewrites the driver mailbox with `BNX2_DRV_MSG_CODE_FW_TIMEOUT`.
- Link reporting control flows through `BNX2_LINK_STATUS` bits. The driver writes link-up/down, speed, autoneg, pause, parallel-detect, SerDes, and heartbeat-expired state for firmware and later reads the same layout to update software link state.
- Diagnostics use the MCP CPU registers, bootcode state offsets, and `DP_SHMEM_LINE()` to dump firmware/MCP state when firmware synchronization fails.
- NVRAM control depends on `struct flash_spec` and its flags. The implementation uses these flags to decide whether to enable write-enable commands, translate buffered flash addresses, and handle buffered versus non-buffered erase/write paths.

## State And Data Model

- Hardware state is represented almost entirely as numeric register offsets and bit masks. The blocks are grouped by hardware engine: TXP, TPAT, RXP, COM, CP, MCP, PHY, shared memory, bootcode state, and firmware capability areas.
- Per-packet software state is split between hardware descriptor rings (`struct bnx2_tx_bd`, `struct bnx2_rx_bd`, defined earlier in the file) and software sidecars in this chunk. RX buffers track aligned data pointers or page pointers plus DMA mappings; TX buffers track `sk_buff`, DMA mapping, GSO state, and fragment count.
- Per-queue state lives in `struct bnx2_tx_ring_info` and `struct bnx2_rx_ring_info`, including producer/consumer indices, mailbox/register addresses, descriptor memory, software buffer arrays, and DMA addresses.
- Per-interrupt/NAPI state lives in `struct bnx2_napi`, including a union for MSI versus MSI-X status block formats, hardware consumer pointers, interrupt number, optional CNIC tag/presence, and embedded RX/TX ring state.
- Adapter-wide state lives in `struct bnx2`. The beginning of the struct is intentionally performance-sensitive, grouping `regview`, device pointers, interrupt semaphore, flags, NAPI rings, and hot RX/TX sizing before slower-path configuration and firmware state.
- Firmware blob state is split between cached Linux firmware handles in `struct bnx2` and big-endian on-disk structures in this chunk. Consumers must convert fields with `be32_to_cpu()`.
- Shared-memory mailbox state uses `bp->shmem_base` plus offsets in this chunk; the helper functions in `bnx2.c` read/write through PCI config register-window access, not through direct C structure overlays.

## Dependencies

- This chunk depends on earlier declarations in `bnx2.h`: descriptor structs (`struct bnx2_tx_bd`, `struct bnx2_rx_bd`), status/statistics block structs, `struct l2_fhdr`, and many register constants used by masks such as `BNX2_NVM_CFG1_*`.
- It depends on Linux networking and PCI types/macros: `struct net_device`, `struct pci_dev`, `struct napi_struct`, `struct sk_buff`, `struct page`, `dma_addr_t`, `atomic_t`, `spinlock_t`, `struct timer_list`, `struct work_struct`, `irq_handler_t`, `IFNAMSIZ`, `ETH_ZLEN`, `ETH_HLEN`, `ETH_DATA_LEN`, `NET_SKB_PAD`, `PAGE_SHIFT`, `HZ`, `readl`, `writel`, `writew`, `PTR_ALIGN`, `DEFINE_DMA_UNMAP_ADDR`, and endian types such as `__be32`.
- Optional CNIC integration is gated by `BCM_CNIC` and depends on `struct cnic_ops`, `struct cnic_eth_dev`, RCU pointer annotations, and a CNIC probe callback.
- Runtime consumers in `bnx2.c` include PHY setup/link code, multicast/unicast filter programming, RX/TX interrupt handling, firmware request/validation/loading, NVRAM access, chip reset, diagnostics, power management, ring allocation/free, and ethtool operations.

## Risks And Edge Cases

- The ring wrap macros intentionally skip from the last descriptor in a page to `x + 2`. Any caller that assumes a simple modulo increment can corrupt descriptor accounting or overwrite boundary entries.
- `BNX2_RX_RING_IDX(x)` and `BNX2_RX_PG_RING_IDX(x)` implicitly reference `bp`. They are fragile outside functions that have a correctly typed and initialized `struct bnx2 *bp` in scope.
- `BNX2_PAGE_BITS` caps ring page size at 16 KiB even when the CPU page size is larger. Descriptor count and RV2P page-size fixups are derived from that capped size, so changing it affects both host rings and firmware instruction patching.
- `get_l2_fhdr()` relies on RX data buffers being allocated with enough headroom for alignment plus `NET_SKB_PAD`. Callers in RX allocation and receive paths use it to prefetch and to reserve skb headroom; a mismatch would move the hardware L2 header interpretation.
- Firmware file structures are packed by ordinary C struct layout, not explicitly annotated in this chunk. The loader checks only minimum firmware size and section offset/length constraints; compatibility depends on the firmware blob matching this exact big-endian layout.
- `DP_SHMEM_LINE()` evaluates `offset` multiple times only as an expression argument and reads four adjacent words. It is diagnostic-only, but using it on side-effecting offset expressions would be unsafe.
- MMIO access macros do no barriers beyond the semantics of `readl`/`writel`/`writew`, and do not validate offsets. Incorrect constants can directly touch wrong hardware registers.
- Shared-memory and bootcode offsets are protocol contracts with firmware. Incorrect message codes, masks, sequence handling, or timeout values can leave the driver and firmware out of sync during reset, suspend, shutdown, WOL, or diagnostics.

## Unresolved Cross-Chunk References

- Earlier chunks define the hardware descriptor/status/statistics/header structures used directly here: `struct bnx2_tx_bd`, `struct bnx2_rx_bd`, `struct status_block`, `struct status_block_msix`, `struct statistics_block`, and `struct l2_fhdr`.
- Earlier chunks also define many register constants referenced by the implementation paths that consume these structures, including PCI config, EMAC, RPM, RV2P, context, host-coalescing, and NVM registers.
- The `FW_MIPS_FILE_*` and `FW_RV2P_FILE_*` firmware file-name constants are consumed near the firmware structures but are outside this chunk.
- `bnx2_shmem_rd()`, `bnx2_shmem_wr()`, `bnx2_reg_rd_ind()`, and `bnx2_reg_wr_ind()` are implementation helpers in `bnx2.c`, not visible in this header chunk.
- Lines 7358-7368 define `BNX2_BC_STATE_RESET_TYPE_DRV_*` using unprefixed names such as `DRV_MSG_CODE`, `DRV_MSG_CODE_RESET`, `DRV_MSG_CODE_UNLOAD`, `DRV_MSG_CODE_SHUTDOWN`, `DRV_MSG_CODE_WOL`, and `DRV_MSG_CODE_DIAG`. Within the visible Broadcom driver subtree, the defined names are `BNX2_DRV_MSG_CODE*`, and `BNX2_DRV_MSG_CODE_WOL` is not present. These macros appear unused in `bnx2.c`, but if compiled by a new consumer they would require aliases or corrected names.
- Line 7200 spells `#define BNX2_SHARED_HW_CFG POWER_CONSUMED 0x00000038`, which creates a function-like macro-style token sequence rather than a usable `BNX2_SHARED_HW_CFG_POWER_CONSUMED` constant. No in-subtree user was found, so this is likely dormant but should be treated as a source-contract hazard.

