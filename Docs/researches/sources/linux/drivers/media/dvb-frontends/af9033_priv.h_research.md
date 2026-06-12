# Research: sources/linux/drivers/media/dvb-frontends/af9033_priv.h

## Purpose
This private header provides AF9033 internal register/value structures and the lookup tables needed for clocking, bandwidth coefficients, SNR conversion, OFSM initialization, and tuner-specific initialization.

## Important APIs/data structures
- `struct reg_val` and `struct reg_val_mask` model raw and masked register writes.
- `struct coeff` maps clock and bandwidth to 36-byte coefficient blocks.
- `struct clock_adc` maps crystal clock to ADC clock.
- `struct val_snr` and tables such as `power_reference` support signal/stat conversion.
- `clock_adc_lut`, `coeff_lut`, `ofsm_init*`, and `tuner_init_*` arrays are consumed by `af9033.c`.

## Control flow
The header has no direct control flow. `af9033_init()` selects OFSM and tuner tables by tuner ID and writes them with `af9033_wr_reg_val_tab()`. `af9033_set_frontend()` selects coefficient and ADC-clock entries by clock and bandwidth. Status helpers use private reference tables to scale signal values.

## Dependencies
It includes DVB frontend definitions, AF9033 public config, `math64`, regmap, kernel helpers, and integer-log support. Its symbols are private to the AF9033 C implementation.

## Integration points
Adding support for a new tuner or clock requires coordinated updates to this header, `af9033.h`, and the table-selection logic in `af9033.c`. The tables define the actual hardware programming behavior behind the public DVB operations.

## Risks
Opaque hardware tables are difficult to validate by inspection and can fail only on specific tuner variants. Table lengths interact with `MAX_TAB_LEN` in `af9033_wr_reg_val_tab()`. Clock and coefficient coverage must match probe validation; otherwise users see tuning-time failures after successful compile.

## Test/build signals
Build signal is successful resolution of all table names referenced by `af9033.c`. Runtime signals are successful init for each tuner ID, no `tab len` warnings, successful coefficient lookup for tuned bandwidths, and plausible strength/CNR values.
