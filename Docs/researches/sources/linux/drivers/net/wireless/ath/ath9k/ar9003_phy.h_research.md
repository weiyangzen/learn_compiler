# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_phy.h

## Purpose
`ar9003_phy.h` defines the AR9003 PHY register map, bit masks, field shifts, helper address macros, noise-floor limits, PAPRD registers, RTT table access fields, spectral/radar/watchdog fields, antenna-diversity fields, and per-chain register offset macros used by AR9003 PHY, PAPRD, RTT, MCI, and related ath9k code.

## Important APIs/Data Structures
- The file is macro-only and does not declare C functions or structs.
- Register regions include channel registers (`AR_CHAN_BASE`), MRC registers, AGC registers, state-machine/SM registers, per-chain CHAN/AGC/SM regions, global registers, 65 nm radio registers, PAPRD registers, RTT table registers, and watchdog registers.
- Helper macros compute per-chain addresses such as `AR_PHY_NEW_ADC_DC_GAIN_CORR(_i)`, `AR_PHY_SWITCH_CHAIN(_i)`, `AR_PHY_EXT_ATTEN_CTL(_i)`, `AR_PHY_RXGAIN(_i)`, `AR_PHY_PDADC_TAB(_i)`, `AR_PHY_CAL_MEAS_*(_i)`, `AR_PHY_RTT_TABLE_SW_INTF_B(i)`, and `AR_PHY_RTT_TABLE_SW_INTF_1_B(i)`.
- Dynamic address macros vary by chip revision, for example `AR_PHY_TEST(_ah)`, `AR_PHY_TEST_CTL_STATUS(_ah)`, `AR_PHY_CHAN_INFO_MEMORY(_ah)`, `AR_PHY_TX_IQCAL_CONTROL_*(_ah)`, and several 65 nm top/therm/xtal/PMU registers.
- Important field groups include spur mitigation, ANI thresholds, AGC/CCA, antenna diversity, RF bus request/grant, channel mode, spectral scan, radar, watchdog status/control, PAPRD trainer/status/table, TX forced gain, TPC/thermal/voltage, RTT restore and table access, and manual peak detector calibration.

## Control Flow
- This header has no executable control flow, but it shapes control flow in consumers by providing field names for `REG_RMW_FIELD`, `REG_READ_FIELD`, `SM`, and `MS`.
- Channel and spur programming in `ar9003_phy.c` uses timing, spur mask, PHY mode, synthesizer, RF bus, and chain-mask definitions from this file.
- PAPRD flow in `ar9003_paprd.c` uses PAPRD control, trainer, status, PA memory, power-rate, TPC, thermal, and forced-gain definitions.
- RTT flow in `ar9003_rtt.c` uses `AR_PHY_RTT_CTRL`, `AR_PHY_RTT_CTRL_*`, `AR_PHY_RTT_SW_RTT_TABLE_*`, and per-chain RTT table interface macros.
- MCI flow uses global PHY and test/observation definitions such as `AR_PHY_GLB_CONTROL`, `AR_PHY_TEST_CTL_STATUS`, and calibration control bits.

## Dependencies
- Many macros invoke chip-revision predicates such as `AR_SREV_9300`, `AR_SREV_9462`, `AR_SREV_9485`, `AR_SREV_9550`, `AR_SREV_9561`, and `AR_SREV_9565`; the including translation unit must provide these.
- Field macros are designed for ath9k bitfield helpers and assume standard `SM`/`MS`/`REG_*` usage.
- The header assumes ath9k constants such as chain counts and register helper conventions from surrounding driver headers.

## Integration Points
- This header is a shared register contract for `ar9003_phy.c`, `ar9003_paprd.c`, `ar9003_rtt.c`, `ar9003_mci.c`, and other AR9003 calibration/power code.
- It bridges hardware documentation into driver code by naming offsets and fields used in initialization tables, reset flows, calibration, power-save restore, spectral scan, DFS radar, and watchdog recovery.
- Per-chain offset macros are central for multi-chain RF paths and are used where code loops over chain masks.

## Risks
- Macro-only register maps are vulnerable to silent copy/paste or revision-offset errors; consumers generally cannot validate addresses at compile time.
- Dynamic macros reference `ah` or `_ah` and must be used only in contexts where the expected hardware pointer name or argument exists.
- Duplicate-looking definitions and revision-specific address shifts make it easy to select the wrong register for AR9561/AR9485/AR9462 variants.
- Field mask/shift mismatches can corrupt unrelated bits because most consumers use read-modify-write operations.
- Since this file is included broadly, changing a macro can affect PHY, PAPRD, RTT, MCI, spectral, radar, and watchdog behavior at once.

## Test/Build Signals
- Build validation comes from compiling all users of the header across chip/revision and configuration paths.
- Runtime validation is indirect: channel tuning, PAPRD training, RTT restore, spectral scan, watchdog handling, antenna diversity, and MCI observation setup all exercise these definitions.
- Focused register-write tests or hardware traces should compare expected addresses/fields for AR9300, AR9485, AR9462, AR9550, AR9561, and AR9565 paths.
