# Research: sources/linux/drivers/net/wireless/ath/ath9k/common-debug.c

## Purpose
`common-debug.c` implements shared debugfs readers and RX statistic accounting for common ath9k code. It exposes base/modal EEPROM dumps, aggregate RX counters, and per-PHY-error counters.

## Important APIs/Data Structures
- Exported APIs are `ath9k_cmn_debug_modal_eeprom()`, `ath9k_cmn_debug_base_eeprom()`, `ath9k_cmn_debug_stat_rx()`, `ath9k_cmn_debug_recv()`, and `ath9k_cmn_debug_phy_err()`.
- `struct ath_rx_stats` stores RX packet/byte totals, CRC/decrypt/MIC errors, delimiter errors, PHY error histogram, OOM/rate/fragment counters, beacon and spectral counters.
- File operations include `fops_modal_eeprom`, `fops_base_eeprom`, `fops_recv`, and `fops_phy_err`.

## Control Flow
- EEPROM readers allocate bounded text buffers, call `ah->eep_ops->dump_eeprom()` with base/modal selector, copy to userspace, and free buffers.
- `ath9k_cmn_debug_stat_rx()` increments global RX totals and error buckets from `struct ath_rx_status`.
- `recv` and `phy_err` debugfs readers format current counters into temporary buffers and return them through `simple_read_from_buffer()`.

## Dependencies
- Depends on `common.h`, Linux debugfs/file APIs, EEPROM ops, RX status bit definitions, and `ATH9K_PHYERR_*` constants.
- Exports symbols for use by full ath9k and shared common debug consumers.

## Integration Points
- `debug.c` registers these files under the ath9k debugfs directory and delegates RX accounting through `ath_debug_stat_rx()`.
- Spectral and DFS paths increment fields defined in `struct ath_rx_stats` through debug macros.

## Risks
- Fixed-size buffers must remain large enough for formatted output; code clamps length but truncated diagnostics may hide details.
- RX statistic increments are not explicitly synchronized here; callers rely on debug-stat tolerance for races.
- EEPROM dump callbacks must respect passed buffer sizes.

## Test/Build Signals
- Build depends on `CONFIG_ATH9K_COMMON_DEBUG`; otherwise header stubs remove functionality.
- Runtime signals include readable `base_eeprom`, `modal_eeprom`, `recv`, and `phy_err` debugfs files and plausible RX error counters.
