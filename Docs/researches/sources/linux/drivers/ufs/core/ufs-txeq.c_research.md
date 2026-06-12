# Research: sources/linux/drivers/ufs/core/ufs-txeq.c

## Purpose
`ufs-txeq.c` implements adaptive UFS TX equalization and TX Equalization Training (TX EQTR) for high-speed gears, including capability discovery, preset filtering, FOM evaluation, adaptation-length calculation, settings application, and manual retraining.

## Important APIs/Data Structures
- Public APIs: `ufshcd_apply_tx_eq_settings()`, `ufshcd_print_tx_eq_params()`, `ufshcd_is_txeq_presets_used()`, `ufshcd_is_txeq_preset_selected()`, `ufshcd_config_tx_eq_settings()`, `ufshcd_apply_valid_tx_eq_settings()`, and `ufshcd_retrain_tx_eq()`.
- Module parameters: `use_adaptive_txeq`, `adaptive_txeq_gear`, `use_txeq_presets`, and `txeq_presets_selected[]`.
- Static tables map gears to UniPro/M-PHY attributes and define eight TX EQ presets.
- Important state includes `struct ufshcd_tx_eq_params`, `struct ufshcd_tx_eq_settings`, `struct ufshcd_tx_eqtr_record`, `struct ufshcd_tx_eqtr_data`, and `struct tx_eqtr_iter`.

## Control Flow
- Configuration exits early unless TX EQ is supported, adaptive TX EQ is enabled, target power mode is valid, and gear/rate meet thresholds.
- If no valid cached params exist or retraining is forced, `ufshcd_tx_eqtr()` prepares the link at HS-G1, notifies variant ops, runs `__ufshcd_tx_eqtr()`, records results, and optionally restores old power mode on failure.
- EQTR computes `PA_TXADAPTLENGTH_EQTR`, reads local and peer TX EQ capabilities, iterates valid preshoot/deemphasis combinations, applies EQTR settings, triggers UIC EQTR, reads RX FOM values, and keeps the best per-lane settings.
- Applying settings composes per-lane bitfields, writes local and peer TX EQ settings, and configures pre-coding for HS-G6 and above.
- Manual retraining pauses command processing, scales clocks up, negotiates a target power mode, forces TX EQTR, and performs a power-mode change to apply the new settings.

## Dependencies
Depends on UFS UniPro/M-PHY constants, UIC DME get/set operations, UFS power-mode changes, variant ops, clock scaling, command-processing pause/resume, runtime hold/release, and TX EQ structures defined in UFS headers.

## Integration Points
Called from UFS power-mode negotiation/change paths and exposed through debugfs retraining controls in `ufs-debugfs.c`. Variant drivers can influence FOM collection, EQTR setting application, and notifications through `ufshcd-priv.h` wrappers.

## Risks
Training runs on live link state and can disrupt I/O if command processing or power-mode restoration is mishandled. Gear-specific adapt-length math must match MIPI/UFS specs. Cached parameters and record data must remain coherent across retraining, resets, and variant-specific behavior.

## Test/Build Signals
`ufs-txeq.o` is always part of `ufshcd-core`, but behavior requires `UFSHCD_CAP_TX_EQUALIZATION` and `use_adaptive_txeq=1`. Signals include successful power-mode changes at HS-G4+, FOM matrices in debugfs, `tx_eq_ctrl` retrain success, and recovery from failed DME/UIC operations.
