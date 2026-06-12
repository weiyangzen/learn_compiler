# Research: sources/linux/drivers/net/wireless/ath/ath9k/calib.c

## Purpose
`calib.c` implements common ath9k calibration support, especially noise-floor calibration history, loading filtered NF values into baseband, reading completed NF results, resetting per-calibration state, and fast NF response when beacons are stuck.

## Important APIs/Data Structures
- Exported APIs: `ath9k_hw_getchan_noise()`, `ath9k_hw_reset_calvalid()`, `ath9k_hw_start_nfcal()`, `ath9k_hw_loadnf()`, `ath9k_hw_getnf()`, `ath9k_init_nfcal_hist_buffer()`, and `ath9k_hw_bstuck_nfcal()`.
- `struct ath9k_hw_cal_data` supplies `nfCalHist`, channel identity, and `cal_flags`.
- `struct ath9k_nfcal_hist` stores rolling NF readings, current index, private filtered NF, and invalid sample countdown.
- `struct ath_nf_limits` provides nominal/min/max/calibrated bounds for 2 GHz and 5 GHz.
- `NFCAL_PENDING` and `NFCAL_INTF` flags distinguish in-progress calibration and interference handling.

## Control Flow
- NF history update inserts each chain reading, maintains a five-sample rolling median, and caps high NF unless interference mode is active.
- `ath9k_hw_start_nfcal()` sets AGC control bits to trigger calibration, optionally allowing hardware NF update.
- `ath9k_hw_loadnf()` writes chosen NF values to NF registers, forces a baseband load, waits up to the long-frame timeout, restores ongoing NF settings if needed, and resets register max CCA power to `-50`.
- `ath9k_hw_getnf()` refuses incomplete calibrations, reads hardware NF, sanitizes values, checks EEPROM threshold, updates history/caldata, and refreshes `ah->noise`.
- `ath9k_hw_bstuck_nfcal()` starts or collects NF calibration when beacon-stuck recovery suspects interference.

## Dependencies
- Depends on `hw.h`, `hw-ops.h`, Linux `sort`, jiffies/udelay, EEPROM ops, register macros, and channel flag predicates.
- Exported symbols are used by channel reset, beacon-stuck recovery, debug NF dump/override, and RX signal processing.

## Integration Points
- `beacon.c` invokes `ath9k_hw_bstuck_nfcal()` after repeated missed beacons.
- `common-spectral.c` reads calibrated NF to report spectral noise.
- `debug.c` can display NF history and force `nf_override`, which routes through `ath9k_hw_loadnf()`.
- Survey/noise reporting relies on `chan->noisefloor` and `ah->noise` updated here.

## Risks
- NF register loading is timing-sensitive; timeout handling intentionally avoids loading unsafe values that could cause RX deafness.
- Incorrect chainmask/HT40 filtering can write or read nonexistent extension-chain registers.
- Interference bypass of max NF capping is deliberate but can skew noise estimates if not cleared.
- EEPROM threshold and NF limits are hardware-specific and can hide calibration problems if wrong.

## Test/Build Signals
- Build signals include availability of NF register arrays and hardware ops.
- Runtime signals include calibration debug messages, `dump_nfcal`, `nf_override`, RX signal/noise stability, stuck-beacon recovery, and lack of `-ETIMEDOUT` NF load reports.
