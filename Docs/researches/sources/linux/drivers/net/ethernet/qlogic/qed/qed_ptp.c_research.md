# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ptp.c

## Purpose
`qed_ptp.c` implements QED Ethernet PTP hardware timestamp operations. It enables/disables timestamp hardware, configures packet filters, reads RX/TX timestamps and the PHC cycle counter, and adjusts clock frequency through NIG time-generator drift registers.

## Important APIs/Data Structures
- `qed_ptp_ops_pass` exports the `struct qed_eth_ptp_ops` callbacks.
- `qed_ptp_hw_enable()` acquires a PTT, obtains the per-port PTP resource lock, resets filter/timestamp registers, initializes the free-running counter, and enables timestamp output.
- `qed_ptp_hw_disable()` disables filters and timestamping, unlocks the resource, releases the PTT, and clears `p_ptp_ptt`.
- `qed_ptp_hw_cfg_filters()` maps `enum qed_ptp_filter_type` and TX mode into NIG RX/TX enable, parameter mask, and rule mask registers.
- `qed_ptp_hw_read_rx_ts()`, `qed_ptp_hw_read_tx_ts()`, `qed_ptp_hw_read_cc()`, and `qed_ptp_hw_adjfreq()` provide timestamp and clock operations.

## Control Flow
Enable maps the current MFW port to a PTP lock resource, handles firmware-lock unsupported cases by granting ownership only to the first PF on a port, then programs baseline NIG PTP registers. Filter configuration selects masks for PTP v1/v2, L2/L4, event/general, or all/none modes and resets stale RX timestamps. Timestamp reads check a valid bit in the sequence register, read LSB/MSB timestamp halves, assemble a 64-bit value, and reset the sequence register to accept a new timestamp. Frequency adjustment converts signed ppb into drift period, drift adjustment value, and direction, writes the drift config only after the reset bit is observed, then releases reset.

## Dependencies
The file depends on `qed_hw.h` register read/write APIs, `qed_mcp.h` resource locking, QED device/PTT types, L2 PTP operation types, and PTP/NIG register constants from `qed_reg_addr.h`.

## Integration Points
`qed_ptp_ops_pass` is consumed by the Ethernet side of QED. It stores the active PTP PTT in `QED_LEADING_HWFN(cdev)->p_ptp_ptt`, uses MCP resource locks to coordinate per-port ownership, and programs shared NIG timestamp/filter registers that are defined in `qed_reg_addr.h`.

## Risks
Most operations assume PTP has been enabled and `p_ptp_ptt` is valid. Resource locking fallback relies on PF ordering when MFW does not support locks. Filter masks are fixed hardware constants; incorrect mappings would silently timestamp the wrong traffic. The ppb conversion uses signed 64-bit arithmetic and a special case for 1 ppb to avoid overflow.

## Test/Build Signals
Build requires Ethernet PTP ops types and NIG register definitions. Runtime signals include successful PTP enable/disable lock handling, valid RX/TX timestamps after configured PTP packets, monotonic PHC reads, and measurable frequency adjustment behavior for positive, negative, zero, and 1 ppb cases.
