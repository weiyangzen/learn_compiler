# Research: sources/linux/drivers/net/ethernet/sun/cassini.h

## Purpose
`cassini.h` is the hardware contract for the Sun Cassini, Cassini+, and related Saturn Ethernet driver. It defines the memory-mapped register layout, bit fields, descriptor formats, header-parser firmware tables, ring sizing, PHY constants, and the main private driver state used to drive the device. The file is not executable by itself; it supplies the constants and structures that let the C driver program DMA engines, MAC/PCS/MIF blocks, receive header parsing, interrupt handling, and device reset paths consistently.

## Important APIs/Data Structures
- Register map macros: `REG_*`, `REG_PLUS_*`, and `REG_MINUS_*` cover global/BIM, interrupt, TX DMA, RX DMA, header parser, MAC, MIF, PCS/Serialink, expansion ROM, secondary local bus, and entropy-device areas.
- Interrupt and error masks: `INTR_*`, `INTR_ERROR_MASK`, `PCI_ERR_*`, MAC status bits, MIF status bits, and PCS link-change bits describe which hardware events are fatal, diagnostic, or normal completion signals.
- TX/RX DMA ring definitions: `TX_DESC_RING_INDEX`, `RX_DESC_RING_INDEX`, `RX_COMP_RING_INDEX`, `N_TX_RINGS`, `N_RX_DESC_RINGS`, `N_RX_COMP_RINGS`, `TX_DESC_RING_SIZE`, `RX_DESC_RING_SIZE`, and `RX_COMP_RING_SIZE`.
- Descriptor formats: `struct cas_tx_desc`, `struct cas_rx_desc`, and `struct cas_rx_comp` define host-visible DMA descriptor and completion entries, with many `TX_DESC_*` and `RX_COMP*_*` masks for field extraction.
- Header parser firmware model: `cas_hp_inst_t`, parser opcodes such as `OP_EQ`, output opcodes such as `LD_FID` and `LD_SUM`, parser state constants, `CAS_PROG_IP46TCP4_PREAMBLE`, and optional parser tables selected by `USE_HP_*` and `HP_*_DEFAULT` macros.
- Driver-private state: `struct cas` aggregates MMIO base, descriptor indices, NAPI object, power-management state, descriptor memory, skb/page tracking, small TX buffers, statistics, PCI/PHY/link state, reset work, tuning values, DMA addresses, netdev/pci pointers, Open Firmware node, and firmware metadata.
- Support structures: `cas_page_t`, `struct cas_init_block`, `struct cas_tiny_count`, and `enum link_state`.
- Utility macros: `CAS_BASE`, `CAS_VAL`, `CAS_TX_RINGN_BASE`, `TX_DESC_NEXT`, `RX_DESC_ENTRY`, `RX_COMP_ENTRY`, `TX_BUFF_COUNT`, `TX_BUFFS_AVAIL`, and `CAS_ALIGN`.

## Control Flow
This header encodes control flow through state, masks, and ring movement rather than through functions. Initialization flow is implied by register groups: global interrupt masks and BIM/PCI controls are configured first, reset bits such as `SW_RESET_TX` and `SW_RESET_RX` are written and polled until clear, TX/RX descriptor bases are installed, parser/MAC/PCS/MIF blocks are configured, and then DMA enable bits are set.

Transmit flow is represented by `struct cas_tx_desc` entries. Software fills `control` with buffer length, checksum metadata, SOF/EOF, and interrupt request flags, writes the buffer DMA address, advances `tx_new`, and uses `REG_TX_KICKN()` to expose work to hardware. Completion is tracked by `REG_TX_COMPN()`, optional TX completion writeback fields, and ring arithmetic macros that compare `tx_old` and `tx_new`.

Receive flow is represented by free-buffer descriptors and completion entries. Software posts page-backed `struct cas_rx_desc` buffers, kicks RX with `REG_RX_KICK`, and consumes `struct cas_rx_comp` records from the completion ring. Completion words encode data/header offsets, indices, parser results, checksum values, packet length, multicast/hash match status, and bad/length-mismatch conditions. `RX_INDEX_*` macros define how descriptor ring, index, and release status are packed into the completion feedback path.

Header parsing has its own microcoded transition flow. Each `cas_hp_inst_t` entry matches packet words by mask/value and comparison opcode, selects success and failure offsets/next states, and optionally emits parser outputs. The optional firmware tables implement variants for IPv4/IPv6 TCP parsing, no-HTTP reassembly, IPv4 fragments, batching, descriptor-corruption workaround behavior, encryption detection, or a null parser.

Link management flow is captured in `enum link_state` and `struct cas` fields such as `link_timer`, `reset_task`, `reset_task_pending*`, `link_transition`, and PHY/PCS constants. The including driver uses these definitions to progress through autonegotiation, forced-link retries, link-up state, and reset work.

## Dependencies
- Kernel networking and PCI types are assumed by the structures: `struct net_device`, `struct net_device_stats`, `struct pci_dev`, `struct napi_struct`, `struct sk_buff`, `struct sk_buff_head`, and `struct page`.
- Kernel synchronization and work primitives are assumed: `spinlock_t`, `struct mutex`, `struct timer_list`, `struct work_struct`, `atomic_t`, and `struct list_head`.
- DMA and MMIO types are assumed: `dma_addr_t`, `void __iomem *`, `__le64`, `u8`, `u16`, `u32`, and `u64`.
- Optional Open Firmware integration is guarded by `CONFIG_OF` through `struct device_node *of_node`.
- Several ring-count aliases depend on maximum ring constants such as `MAX_TX_RINGS`, `MAX_TX_RINGS_MASK`, and `MAX_RX_DESC_RINGS` being defined by the including driver context.

## Integration Points
- The register macros are the only stable names the implementation can use when issuing MMIO reads/writes to Cassini blocks.
- Descriptor, completion, and init-block structures define the DMA ABI between host memory and the device; their layout and alignment comments are part of the hardware contract.
- Header parser firmware arrays integrate with parser RAM programming through `REG_HP_INSTR_RAM_*`, `REG_HP_DATA_RAM_FDB_ADDR`, and `REG_HP_FLOW_DB*`.
- MAC, MIF, PCS, and PHY constants integrate link setup, MDIO/MII register access, autonegotiation, pause flow control, multicast filtering, and statistics gathering.
- `struct cas` is the shared private state object tying netdev state, PCI/MMIO resources, DMA rings, NAPI, reset work, link state, page recycling, and firmware loading together.

## Risks
- Register fields are dense and hardware-specific; incorrect masks, shifts, or enable ordering can cause DMA hangs, dropped packets, corrupted descriptors, or lost interrupts.
- The file documents strict alignment requirements for descriptor rings and TX completion writeback. Breaking the ring sizes or init-block layout can violate device DMA requirements.
- RX completion parsing differs between Cassini and Cassini+ for some fields, such as encrypted-packet and L3 header offset handling, so shared code must gate interpretation on device flags.
- Parser firmware tables are conditional and state-machine based; a small state, offset, or output-field error can misclassify traffic, break checksum assist, or trigger unwanted reassembly/batching.
- Link and reset state fields imply asynchronous timer/work interactions. Driver code using this state must preserve locking and lifetime expectations around reset, suspend/resume, and close.
- `struct cas` is broad shared state. Changes to field meaning or ring indices can affect TX, RX, statistics, PHY, reset, firmware, and power-management paths at once.

## Test/Build Signals
- Compile-time `#error` checks enforce descriptor and completion ring index ranges from 0 through 8.
- Conditional parser firmware selection through `USE_HP_*` and `HP_*_DEFAULT` macros is a build-time signal that different parser behavior can be compiled in.
- `CONFIG_OF` changes whether Open Firmware node state is present in `struct cas`.
- Hardware diagnostics are exposed through BIST, state-machine, status, and counter registers for BIM, TX, RX, header parser, MAC, MIF, PCS, and entropy blocks.
- The most relevant runtime validation signals are successful reset polling, interrupt status without `INTR_ERROR_MASK` bits, TX/RX ring progress, valid RX completions, stable link state, and MAC/PCS/MIF diagnostic counters.
