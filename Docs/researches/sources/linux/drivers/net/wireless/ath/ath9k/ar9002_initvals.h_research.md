# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9002_initvals.h

## Purpose

This header is a data source for AR9002-family ath9k hardware initialization. It contains static register/value tables for AR9280, AR9285, AR9287, and AR9271 variants, split by chip revision, operating mode, gain profile, and special cases such as AR9287 channel-14 CCK FIR coefficients. The file has no functions; its purpose is to provide compile-time initialization payloads consumed by the ath9k hardware setup paths.

## Important APIs/Data Structures

- Every object is a `static const u32` two-dimensional array, so the important contract is table shape rather than callable API.
- `[][5]` mode tables use one register address column followed by four mode-specific values. The comments identify the value order as `5G_HT20`, `5G_HT40`, `2G_HT40`, and `2G_HT20`.
- `[][2]` common tables use one register address column and one all-modes value column.
- `ar9280Modes_9280_2`, `ar9285Modes_9285_1_2`, `ar9287Modes_9287_1_1`, and `ar9271Modes_9271` are the main per-mode register defaults for each family.
- Gain-profile tables include AR9280 RX gain variants, AR9280/AR9285/AR9287/AR9271 TX gain variants, and AR9285 XE2 normal/high-power tables.
- Special-purpose tables include `ar9280Modes_fast_clock_9280_2`, `ar9280PciePhy_clkreq_always_on_L1_9280`, `ar9287Common_normal_cck_fir_coeff_9287_1_1`, `ar9287Common_japan_2484_cck_fir_coeff_9287_1_1`, and `ar9271Modes_9271_ANI_reg`.

## Control Flow

There is no local control flow in this file. The effective flow is external: ath9k chip attach/reset code selects the table matching the detected silicon revision and runtime channel mode, then iterates rows to write register addresses with either the common all-mode value or the selected mode column. Channel-14 behavior for AR9287 is represented as alternate CCK FIR coefficient tables that are selected by PHY channel setup code when the center frequency is 2484 MHz.

## Dependencies

- The file depends on `u32` being defined by whichever C file or header includes it; it does not include kernel headers itself.
- Table values target register addresses and bit layouts defined elsewhere, especially MAC/BB/RF register headers and `ar9002_phy.h`.
- Consumers must know the implicit column ordering and array width conventions. The header itself documents column names in comments but does not enforce the mapping in types.

## Integration Points

- Hardware initialization code integrates these arrays through `REG_WRITE_ARRAY`-style table iteration and through ini table fields stored on `struct ath_hw`.
- `ar9002_phy.c` directly relies on AR9287 CCK FIR tables indirectly through `ah->iniCckfirJapan2484` and `ah->iniCckfirNormal` when programming 2 GHz channel 14 versus normal 2 GHz channels.
- EEPROM and board configuration paths choose between original, backoff, high-power, normal-power, RX-gain, and TX-gain tables to align register defaults with board calibration and regulatory power behavior.
- The table names encode chip family and revision, so attach code can bind the right table without inspecting contents.

## Risks

- The tables are opaque hardware programming data. A single wrong register address, column value, or row ordering change can break radio bring-up, calibration, transmit power, receive sensitivity, PCIe behavior, or channel-specific compliance.
- The implicit `[][5]` column contract is fragile. Consumers must select the correct index for 5 GHz/2 GHz and HT20/HT40; a swapped column is syntactically valid but functionally damaging.
- Many rows write adjacent PHY, RF, DMA, and baseband registers. Reordering can matter if a consumer assumes table order is hardware-safe.
- Because the arrays are `static const` in a header, each translation unit that includes it gets private definitions. That avoids link conflicts but can increase object size and makes unused-table elimination dependent on compiler/linker behavior.

## Test/Build Signals

- Build signal: compile errors would mainly indicate missing `u32`, malformed initializer dimensions, or inclusion in an unexpected context.
- Hardware bring-up signal: successful ath9k reset and channel initialization on AR9280, AR9285, AR9287, and AR9271 devices is the primary validation path.
- Runtime signal: stable association, expected RSSI/noise behavior, spectral/ANI behavior, and correct TX power across 2 GHz, 5 GHz, HT20, and HT40 modes indicate that the selected tables match hardware.
- Regression signal: failures concentrated on AR9287 channel 14, high-power boards, XE2 boards, fast-clock 5 GHz operation, or AR9271 ANI suggest a mismatched specialized table rather than generic MAC logic.
