# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_rtt.c

## Purpose
`ar9003_rtt.c` implements AR9003 RTT (Radio Retention Table) support for preserving and restoring radio calibration values across retention-aware resets or power transitions. It enables/disables RTT hardware, writes and reads per-chain RTT table entries, stores history in channel calibration data, patches peak-detector calibration values, and performs forced radio restore through the RF bus.

## Important APIs/Data Structures
- Public functions are `ar9003_hw_rtt_enable`, `ar9003_hw_rtt_disable`, `ar9003_hw_rtt_set_mask`, `ar9003_hw_rtt_force_restore`, `ar9003_hw_rtt_load_hist`, `ar9003_hw_rtt_fill_hist`, `ar9003_hw_rtt_clear_hist`, and `ar9003_hw_rtt_restore`.
- RTT hardware is described as one internal table per chain, with six entries per table: DC offset DAC calibration entries, filter calibration, RX gain settings, and peak-detector offset calibration.
- `ah->caldata->rtt_table[chain][index]` stores retained values; `ah->caldata->cal_flags` tracks `RTT_DONE` and `SW_PKDET_DONE`; `ah->caldata->caldac[chain]` supplies peak-detector caldac values.
- Register interfaces are `AR_PHY_RTT_CTRL`, `AR_PHY_RTT_TABLE_SW_INTF_B(chain)`, and `AR_PHY_RTT_TABLE_SW_INTF_1_B(chain)`.
- Timeout constants are `RTT_RESTORE_TIMEOUT`, `RTT_ACCESS_TIMEOUT`, and sentinel `RTT_BAD_VALUE`.

## Control Flow
- `ar9003_hw_rtt_enable` and `ar9003_hw_rtt_disable` toggle `AR_PHY_RTT_CTRL`.
- `ar9003_hw_rtt_set_mask` selects which RTT entries the hardware restore should apply through `AR_PHY_RTT_CTRL_RESTORE_MASK`.
- `ar9003_hw_rtt_load_hist` loops over enabled RX chains and table entries, writing saved `caldata->rtt_table` values with `ar9003_hw_rtt_load_hist_entry`.
- `ar9003_hw_rtt_load_hist_entry` writes the 28-bit data register, programs write mode and address, toggles software table access, waits for hardware access completion, clears write mode, and waits again.
- `ar9003_hw_rtt_fill_hist` loops over enabled RX chains, reads each table entry with `ar9003_hw_rtt_fill_hist_entry`, patches peak-detector entry 5 when applicable, logs the value, and sets `RTT_DONE`.
- `ar9003_hw_rtt_clear_hist` writes zero to every enabled-chain table entry and clears `RTT_DONE` if calibration data exists.
- `ar9003_hw_rtt_restore` checks `caldata`, optionally reapplies peak-detector caldac overrides for 2 GHz or 5 GHz, requires `RTT_DONE`, enables RTT, chooses restore mask `0x30` with software peak detector done or `0x10` otherwise, requests the RF bus, loads saved history, forces restore, releases the RF bus, disables RTT, and returns restore success.

## Dependencies
- Includes `hw.h`, `hw-ops.h`, `ar9003_phy.h`, and `ar9003_rtt.h`.
- Uses ath9k hardware wait and RF bus helpers: `ath9k_hw_wait`, `ath9k_hw_rfbus_req`, and `ath9k_hw_rfbus_done`.
- Uses bit operations on calibration flags: `test_bit`, `set_bit`, and `clear_bit`.
- Uses channel predicate `IS_CHAN_2GHZ` and chain limits such as `AR9300_MAX_CHAINS` and `MAX_RTT_TABLE_ENTRY`.
- Uses peak-detector and RTT register fields defined in `ar9003_phy.h`.

## Integration Points
- The file is conditionally exposed by `ar9003_rtt.h` under `CONFIG_ATH9K_PCOEM`; otherwise callers see no-op stubs.
- RTT restore integrates with reset/calibration flows that hold `struct ath9k_hw_cal_data`.
- RF bus integration stops baseband access before writing RTT history and forcing radio restore.
- Peak-detector calibration integration uses `SW_PKDET_DONE` and `caldac` values to patch entry 5 for chains 0 and 1.

## Risks
- `ar9003_hw_rtt_fill_hist_entry` returns `RTT_BAD_VALUE` on access timeout, and the caller stores it into calibration history before setting `RTT_DONE`; later restore can replay bad values.
- `ar9003_hw_rtt_restore` assumes `ah->caldata` remains valid throughout and directly programs chain 0/1 peak-detector fields when `SW_PKDET_DONE` is set.
- Restore depends on RF bus acquisition; failure logs an error and skips restore, but still follows common cleanup.
- The restore mask constants are literal (`0x30`, `0x10`), so meaning must stay synchronized with hardware documentation.
- Per-chain loops follow `rx_chainmask`; stale or incorrect masks can omit necessary retention values or touch disabled chains.

## Test/Build Signals
- Build coverage requires `CONFIG_ATH9K_PCOEM`; without it, only inline stubs in the header compile.
- Runtime debug uses `ath_dbg(..., CALIBRATE, ...)` for every loaded and read RTT value and `ath_err` when the RF bus cannot be stopped.
- Validation should exercise fill/load/clear/restore with one and multiple RX chains, with and without `SW_PKDET_DONE`, on 2 GHz and 5 GHz channels, and with forced table-access timeout paths.
