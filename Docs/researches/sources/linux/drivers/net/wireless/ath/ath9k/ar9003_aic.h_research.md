# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_aic.h

## Purpose

`ar9003_aic.h` defines the local interface and constants for AR9003 AIC calibration. It gives `ar9003_aic.c` and other ath9k code the state identifiers, SRAM encoding limits, lookup table sizes, Bluetooth control constants, decoded SRAM data structures, and public AIC helper prototypes.

## Important APIs/Data Structures

- Header guard: `AR9003_AIC_H`.
- Table size constants: `ATH_AIC_MAX_COM_ATT_DB_TABLE` and `ATH_AIC_MAX_AIC_LIN_TABLE`.
- Rotation attenuation bounds: `ATH_AIC_MIN_ROT_DIR_ATT_DB`, `ATH_AIC_MIN_ROT_QUAD_ATT_DB`, `ATH_AIC_MAX_ROT_DIR_ATT_DB`, and `ATH_AIC_MAX_ROT_QUAD_ATT_DB`.
- SRAM constants: `ATH_AIC_SRAM_AUTO_INCREMENT`, `ATH_AIC_SRAM_GAIN_TABLE_OFFSET`, `ATH_AIC_SRAM_CAL_OFFSET`, and `ATH_AIC_SRAM_OFFSET`.
- Measurement/control constants: `ATH_AIC_MEAS_MAG_THRESH`, `ATH_AIC_BT_JUPITER_CTRL`, and `ATH_AIC_BT_AIC_ENABLE`.
- `enum aic_cal_state`: `AIC_CAL_STATE_IDLE`, `AIC_CAL_STATE_STARTED`, `AIC_CAL_STATE_DONE`, and `AIC_CAL_STATE_ERROR`.
- `struct ath_aic_sram_info`: decoded SRAM fields for validity, VGA signs, rotation attenuations, and common attenuation selector.
- `struct ath_aic_out_info`: signed linear direct and quadrature path gains used during post-processing.
- Public prototypes: `ar9003_aic_calibration()`, `ar9003_aic_start_normal()`, `ar9003_aic_cal_reset()`, and `ar9003_aic_calibration_single()`.

## Control Flow

This header has no executable control flow. It defines the states used by the implementation:

- `IDLE` means calibration can be started.
- `STARTED` means calibration has been triggered and should be continued/polled.
- `DONE` means processed SRAM is ready for normal AIC operation.
- `ERROR` means calibration or post-processing failed.

The public function prototypes expose staged calibration, single-pass calibration, reset-to-idle, and transition into normal AIC operation.

## Dependencies

- Requires kernel/Atheros types such as `bool`, `u8`, `int16_t`, and `struct ath_hw` to be visible through including context.
- The constants match field packing and register operations used in `ar9003_aic.c`.
- `ATH_AIC_BT_JUPITER_CTRL` is a raw Bluetooth modem register address and `ATH_AIC_BT_AIC_ENABLE` is the bit used to toggle the AIC reference.

## Integration Points

- Included directly by `ar9003_aic.c`.
- Exposes AIC calibration APIs to surrounding ath9k code without exposing helper internals such as interpolation functions or gain-table programming.
- The enum values integrate with `ah->btcoex_hw.aic.aic_cal_state`.
- The SRAM structures mirror fields extracted from and packed into `AR_PHY_AIC_SRAM_*` register fields in the implementation.

## Risks

- Constants are tightly coupled to hardware SRAM layout; changing bounds or offsets without matching register definitions would silently corrupt calibration programming.
- `ATH_AIC_MEAS_MAG_THRESH` is defined here but not used in the paired implementation file, which may signal incomplete or removed logic.
- The header declares `struct ath_hw` pointer APIs without declaring the struct locally; this is acceptable in the current include environment but makes standalone inclusion dependent on prior declarations.
- Raw register addresses in public constants make accidental reuse outside the intended hardware family possible.

## Test/Build Signals

- Build signal: all consumers must see the required integer and boolean types before including this header.
- API signal: consumers can compile against the four AIC helper prototypes and state constants.
- Runtime validation belongs to `ar9003_aic.c`: state transitions should move through idle, started, done/error, and normal start should only succeed after done.
