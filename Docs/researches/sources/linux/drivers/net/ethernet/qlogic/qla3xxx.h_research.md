# Research: sources/linux/drivers/net/ethernet/qlogic/qla3xxx.h

## Purpose

`qla3xxx.h` is the private hardware contract for the QLogic QLA3xxx Ethernet driver. It defines the wire-format IOCBs, register-page layouts, EEPROM/NVRAM image layout, descriptor queue formats, DMA bookkeeping records, driver state flags, and the main `struct ql3_adapter` used by the companion implementation.

The file is not an algorithmic implementation unit. Its role is to keep the driver and QLA3022/QLA3032 firmware in agreement about packed command/completion descriptors, memory-mapped register offsets, bit assignments, and persistent board configuration fields.

## Important APIs and Data Structures

- IOCB definitions include `struct ob_mac_iocb_req`, `struct ob_mac_iocb_rsp`, `struct ib_mac_iocb_rsp`, `struct ob_ip_iocb_req`, `struct ob_ip_iocb_rsp`, `struct ib_ip_iocb_rsp`, and `struct net_rsp_iocb`. These carry transmit commands, completion status, receive indications, DMA addresses, data lengths, checksum flags, and hardware opcodes.
- Register-page structures model the device BAR layout: `struct ql3xxx_common_registers`, `struct ql3xxx_port_registers`, `struct ql3xxx_host_memory_registers`, and `struct ql3xxx_local_ram_registers`.
- EEPROM layout structures include `struct eeprom_port_cfg`, `struct eeprom_bios_cfg`, `struct eeprom_function_cfg`, and `struct eeprom_data`, covering board ID, serial number, MAC addresses, port configuration, table sizing, BIOS options, and checksum.
- Receive and transmit queue data structures include `struct lrg_buf_q_entry`, `struct bufq_addr_element`, `struct ql_rcv_buf_cb`, `struct oal_entry`, `struct oal`, `struct map_list`, and `struct ql_tx_buf_cb`.
- `struct ql3_adapter` is the central driver state object. It binds PCI/netdev handles, NAPI, locks, mapped registers, queue DMA areas, producer/consumer indexes, RX/TX buffer control blocks, NVRAM contents, link state, PHY selection, workqueue items, MTU, device ID, and PHY type.
- Macro and enum groups define IOCB flags, register bits, semaphore ownership fields, PHY/MII/PETBI bits, flash/EEPROM commands, queue sizes, MTU constants, reset/link flags, and PCI IDs.

## Control Flow

The expected flow starts in driver initialization code outside this header. That code maps BAR memory into `ql3_adapter.mmap_virt_base` and typed register pointers, reads EEPROM data into `ql3_adapter.nvram_data`, configures queue DMA areas, then writes host-memory page registers with queue base addresses and lengths.

Transmit flow uses `ql_tx_buf_cb` entries to remember SKBs, DMA mappings, and optional outbound address-list continuations. The driver fills an `ob_mac_iocb_req` or IP IOCB with opcode, flags, length, fragment addresses, and completion identity, then advances request queue producer state.

Receive flow is driven by small and large buffer queues. The driver posts `lrg_buf_q_entry` and small-buffer address elements, consumes `net_rsp_iocb` or inbound MAC/IP IOCB completions, looks up `ql_rcv_buf_cb` records, unmaps DMA, and replenishes buffer queues.

Register access uses the common-page fields and page-specific register structures. The `current_page` field in `ql3_adapter` tracks which 256-byte register page is selected, while semaphores and serial/NVRAM bits coordinate shared access to firmware, flash, PHY, and driver resources.

## Dependencies

This header depends on Linux kernel networking, PCI, NAPI, DMA, workqueue, timer, endian, and SKB types being available through the corresponding C file includes. It uses kernel types such as `u8`, `u16`, `u32`, `__le16`, `__le32`, `dma_addr_t`, `atomic_t`, `spinlock_t`, `struct pci_dev`, `struct net_device`, `struct napi_struct`, `struct sk_buff`, and delayed work types.

The layout depends on QLA3xxx firmware and ASIC register definitions. Many structures are packed or contain little-endian hardware fields, so the driver implementation must use correct endian conversion and DMA mapping APIs around these definitions.

## Integration Points

- The companion `qla3xxx.c` implementation is the primary consumer of this header.
- The networking stack reaches this state through `struct net_device`, NAPI, transmit queues, link state, and ethtool-visible configuration.
- The PCI subsystem supplies device identity, BAR mapping, MSI/MSI-X state, and DMA addressing.
- Firmware integration occurs through IOCB rings, mailbox/common registers, host-memory queue configuration registers, and EEPROM/NVRAM data.
- PHY and link management integrate through MII/PETBI constants, `PHYAddr`, `phyType`, link-state flags, and port configuration bits.

## Risks

- `#pragma pack(1)` and packed hardware layouts make field alignment and compiler behavior critical. Any layout drift breaks firmware communication.
- Many hardware fields are little-endian, while some adapter-side state is CPU-endian. Missing conversion in users of these structures can corrupt descriptors or EEPROM interpretation.
- Queue sizes and descriptor formats are fixed by macros such as `NUM_REQ_Q_ENTRIES`, `NUM_RSP_Q_ENTRIES`, `NUM_LBUFQ_ENTRIES`, and `NUM_SBUFQ_ENTRIES`; changing them without matching hardware setup can overrun rings or starve buffers.
- `struct ql3_adapter` mixes ownership for PCI resources, DMA memory, link state, deferred work, and network queues. Partial initialization or teardown paths must honor the flag bits to avoid leaks or use-after-free.
- EEPROM bitfields in `struct eeprom_bios_cfg` are compiler-layout-sensitive and should not be treated as portable on-disk structures outside the supported kernel/compiler context.

## Test and Build Signals

- A basic build signal is successful compilation of `qla3xxx.c` against this header with no structure, enum, or macro mismatches.
- Runtime probe should validate that PCI IDs `QL3022_DEVICE_ID` and `QL3032_DEVICE_ID` bind, BAR mapping succeeds, EEPROM data parses, and MAC addresses are read from the expected function configuration.
- TX/RX validation should exercise normal MTU and jumbo MTU traffic, descriptor wraparound, fragmented SKBs requiring OAL entries, and receive buffer replenishment.
- Link validation should cover link up/down, optical/copper paths, PHY register access, auto-negotiation, pause settings, and reset work.
- Error-path signals include reset recovery, TX timeout work, MSI enablement, queue allocation flags, and semaphore acquisition for flash/NVRAM/PHY operations.
