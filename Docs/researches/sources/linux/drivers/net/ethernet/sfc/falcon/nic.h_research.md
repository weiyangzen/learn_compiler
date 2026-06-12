# Research: sources/linux/drivers/net/ethernet/sfc/falcon/nic.h

## Purpose
This header declares Falcon-specific NIC state, board/SPI/PHY identifiers, statistics indexes, queue/event/filter/interrupt/global resource operations, and inline wrappers that dispatch from generic code to `struct ef4_nic_type` callbacks.

## Important APIs/Data Structures
Important revision and type constants include `EF4_REV_FALCON_A0`, `EF4_REV_FALCON_A1`, `EF4_REV_FALCON_B0`, `PHY_TYPE_*`, `FALCON_XMAC_LOOPBACKS`, `EF4_PAGE_SIZE`, and `EF4_BUF_SIZE`. Falcon-specific structures include `struct falcon_board_type`, `struct falcon_board`, `struct falcon_spi_device`, `struct falcon_nic_data`, and `struct ef4_farch_register_test`.

Inline helpers include `ef4_nic_rev()`, `ef4_nic_is_dual_func()`, `ef4_event()`, `ef4_event_present()`, `ef4_tx_desc()`, `ef4_tx_queue_partner()`, `ef4_nic_may_push_tx_desc()`, `ef4_rx_desc()`, `falcon_spi_present()`, `falcon_board()`, queue operation wrappers, event operation wrappers, `ef4_update_diff_stat()`, and self-test CPU readers. The header declares many Falcon architecture functions for TX, RX, events, filters, interrupts, flushing, stats, reset, register tests, and generated events.

## Control Flow
Inline queue/event wrappers call function pointers from `efx->type`, keeping higher-level code independent of the concrete Falcon revision. Descriptor helpers index into DMA ring memory. `ef4_event_present()` treats an event as absent only when either dword is all ones, avoiding unsafe single 64-bit comparisons against DMA writes. `ef4_nic_may_push_tx_desc()` clears `empty_read_count` and allows push only when the NIC view was empty and exactly one descriptor was added.

## Dependencies
The header includes Linux timestamp and I2C bit-banging definitions, plus `net_driver.h` and `efx.h`. It depends on queue/channel structures from `net_driver.h`, EF4 bitfield types, loopback definitions, and NIC-type operation tables.

## Integration Points
Falcon implementation files provide the declared TX/RX/event/filter/IRQ/global-resource functions. PHY drivers use `falcon_board()` and PHY type constants. Board support code fills `struct falcon_board_type` and `struct falcon_board`. Stats code uses `FALCON_STAT_*` indexes and `falcon_nic_data::stats`. Register tests use `struct ef4_farch_register_test`.

## Risks
The fast-path inline helpers rely on ring masks and counters being initialized and updated correctly. Event absence detection depends on event clearing with all-ones values. TX push decisions encode hardware bug workarounds, so simplifying them can reintroduce low-level descriptor issues. `falcon_board()` assumes `efx->nic_data` is a valid `struct falcon_nic_data`. The declarations span many files, so callback signature drift will break builds broadly.

## Test/Build Signals
Compilation validates function prototypes against implementations and NIC-type tables. Runtime signals include stable TX descriptor pushes, RX descriptor reads, event queue processing, filter operations, interrupt tests, queue flushing, Falcon board initialization, PHY mode support, and ethtool stats/register tests. Hardware self-tests should exercise register tests and event generation.
