# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_dump.c

## Purpose
`igc_dump.c` provides debug dump routines for selected igc registers and Tx/Rx rings. The output is emitted to the netdev log and gated by driver message-level flags for hardware, Tx completion, Rx status, and packet data.

## Important APIs/Data Structures
The exported routines are `igc_rings_dump(struct igc_adapter *adapter)` and `igc_regs_dump(struct igc_adapter *adapter)`. The local `struct igc_reg_info` maps register offsets to display names, and `igc_reg_info_tbl[]` lists general, interrupt, RX, and TX registers to print.

Ring dumping uses `struct igc_ring`, `struct igc_tx_buffer`, `struct igc_rx_buffer`, `union igc_adv_tx_desc`, `union igc_adv_rx_desc`, `IGC_TX_DESC`, `IGC_RX_DESC`, DMA unmap helpers, and descriptor done bits.

## Control Flow
`igc_regs_dump()` prints a heading and iterates `igc_reg_info_tbl[]`, calling `igc_regdump()`. `igc_regdump()` recognizes queue-array registers and prints queue 0-3 values side by side; all other entries are read once and printed by name.

`igc_rings_dump()` exits immediately unless hardware debug messages are enabled. It prints device and Tx summaries, skips detailed Tx dumps unless Tx-done debug is enabled, then prints Rx summaries and optionally detailed Rx descriptors when Rx-status debug is enabled. Packet hex dumps are additionally gated by packet-data debug and by the presence of skb/page backing data.

## Dependencies
The file includes `igc.h` and depends on netdev logging, netif message macros, descriptor access macros, DMA mapping metadata macros, `print_hex_dump`, endian conversion helpers, and page-address access.

## Integration Points
These functions are diagnostic hooks for existing driver debug flows. They integrate with adapter ring allocation state, descriptor formats, and message-level configuration exposed through ethtool `get_msglevel`/`set_msglevel`.

## Risks
Dumping live rings can race with Tx/Rx processing if callers do not provide appropriate context. Packet data dumping can expose payload contents in logs. The register table only covers a subset of queues and registers; future queue count or register layout changes may make output incomplete or misleading.

## Test/Build Signals
Build signals come from descriptor type and field compatibility with the rest of the driver. Runtime signals are controlled log output when `netif_msg_hw`, `netif_msg_tx_done`, `netif_msg_rx_status`, or `netif_msg_pktdata` are enabled. Useful validation is that dumps do not crash with uninitialized rings and that descriptor indexes correctly mark NTU/NTC positions.
