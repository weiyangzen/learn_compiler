# Research: sources/linux/drivers/net/ethernet/brocade/bna/bna_hw_defs.h

## Purpose

`bna_hw_defs.h` defines BNA hardware-facing limits, interrupt helpers, doorbell helpers, and datapath descriptor structures. It adapts the raw CT/CT2 register definitions from `bfi_reg.h` into BNA-specific initialization and runtime macros.

## Important APIs/Data Structures

Important constants include default ENET resource counts, maximum multicast CAM count, invalid RID, coalescing limits/defaults, Tx/Rx/CQ work-item sizes, VLAN bit math, Tx vector limits, and packet descriptor opcodes/flags. Register init macros include `ct_reg_addr_init()`, `ct_bit_defn_init()`, `ct2_reg_addr_init()`, `ct2_bit_defn_init()`, and `bna_reg_addr_init()`. Interrupt and doorbell helpers include `BNA_IS_MBOX_INTR()`, `BNA_IS_ERR_INTR()`, `bna_halt_clear()`, `bna_mbox_intr_enable()`, `bna_intr_status_get()`, `bna_ib_start()`, `bna_ib_stop()`, `bna_txq_prod_indx_doorbell()`, and `bna_rxq_prod_indx_doorbell()`. Structures include `bna_reg_offset`, `bna_bit_defn`, `bna_reg`, `bna_dma_addr`, `bna_txq_entry`, `bna_rxq_entry`, and `bna_cq_entry`.

## Control Flow

The macros implement inline control flow for interrupt masking/acknowledgement and queue/IB doorbells. `bna_reg_addr_init()` switches by PCI device id to choose CT or CT2 register locations and bit masks. Interrupt status is read and non-mailbox bits are acknowledged. IB start/stop updates INTx masks, configures coalescing, acknowledges events, or disables the interrupt block. Tx/Rx producer-index doorbells write the current producer index to hardware.

## Dependencies

The header includes `bfi_reg.h` for register offsets and interrupt bit masks. It depends on BNA object fields from `bna_types.h` through consumers, Linux `readl`/`writel`, PCI device ids, `BIT()`, and hardware doorbell semantics. `bna_enet.c` uses mailbox/error interrupt macros through `bna.h`.

## Integration Points

`bna_init()` in `bna_enet.c` calls `bna_reg_addr_init()` to initialize interrupt registers and bit definitions. `bna_mbox_handler()` uses the interrupt classification macros. Tx/Rx datapath modules outside the listed set use the queue descriptor structures and producer doorbell helpers. Descriptor constants overlap with `bfi_enet.h` firmware ABI definitions.

## Risks

Many helpers are macros with side effects and local variable declarations. Device-id selection must match the mapped BAR layout, or interrupt masks will be wrong. `bna_intr_status_get()` acknowledges selected bits immediately after reading status. IB ack limits deliberately avoid 16-bit rollover; exceeding assumptions can break interrupt acknowledgements. Descriptor fields require correct endian conversion before hardware consumption.

## Test/Build Signals

Build signals include successful expansion of register/interrupt macros for BNA users. Runtime signals include mailbox interrupts being enabled/disabled correctly, error and halt interrupts being detected, INTx masks changing around IB start/stop, Tx/Rx doorbells advancing queues, and completion entries being parsed with expected flags. Hardware tests should cover CT and CT2 interrupt paths, MSI-X and INTx modes, and high-rate IB acknowledgements near `BNA_IB_MAX_ACK_EVENTS`.
