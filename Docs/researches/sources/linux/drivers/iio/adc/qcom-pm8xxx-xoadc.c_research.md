# Research: sources/linux/drivers/iio/adc/qcom-pm8xxx-xoadc.c

## Purpose

This file implements the Qualcomm PM8xxx XOADC/HKADC block as an IIO ADC driver for PM8018, PM8038, PM8058, and PM8921-era PMICs. It exposes configured analog mux channels, performs absolute and ratiometric calibration, and uses shared Qualcomm VADC scaling helpers to return raw or processed voltage/temperature values.

## Important APIs/Data Structures

- `struct xoadc_channel` describes hardwired mux settings, prescale ratio, IIO type, scale function, and ratiometric reference selector for a hardware channel.
- `struct xoadc_variant` selects variant channel tables and variant quirks such as PM8058 broken ratiometric behavior or PM8921 second-level muxing.
- `struct pm8xxx_chan_info` holds the firmware-instantiated channel: name, hardware channel pointer, calibration mode, decimation, and RSV reference.
- `struct pm8xxx_xoadc` contains regmap, regulator, variant, IIO channel arrays, calibration graphs, completion, and mutex.
- `pm8xxx_xoadc_info` exposes `read_raw` and a two-cell `fwnode_xlate` mapping of premux/prescale plus AMUX.

## Control Flow

Probe selects the PMIC variant from OF match data, parses child nodes into IIO channels, verifies mandatory reference channels, gets the parent regmap and `xoadc-ref` regulator, requests the EOC IRQ, registers the IIO device, and calibrates. Conversion programs AMUX, RSV, analog and digital parameters, enables the ADC arbiter twice as required by vendor-derived sequencing, requests conversion, waits for completion, reads data bytes, and disables the arbiter. Calibration first reads 1.25 V and 0.625 V references for the absolute graph, then reads MUXOFF with two RSV selectors for the ratiometric graph. Processed reads call `qcom_vadc_scale()` with the selected graph and per-channel prescale.

## Dependencies

The driver depends on a parent PMIC regmap, an `xoadc-ref` regulator, a platform IRQ, IIO core, fwnode child parsing, and `qcom-vadc-common` for scaling and decimation translation. Device-tree child nodes must provide two `reg` cells identifying the mux tuple, and reference child nodes are mandatory for calibration.

## Integration Points

The IIO provider is consumed via standard IIO channels and fwnode references. It shares calibration and scaling concepts with `qcom-spmi-vadc.c`, but targets older PM8xxx arbiter registers. The regulator is manually enabled for the driver lifetime and disabled in remove/error paths.

## Risks

Much of the register programming is best-effort from legacy vendor trees rather than a complete public specification. PM8058 ratiometric handling is explicitly marked as broken and uses a workaround path. Missing reference channels make probe fail. Conversion timeout uses a very short microsecond constant as jiffies timeout in the wait call, which should be reviewed against actual kernel API units. The listed source contains a duplicated `AMUX8` table entry in the PM8038 table; that can expose duplicate-looking channels if not intentional.

## Test/Build Signals

Build with the PM8xxx parent, regulator, and IIO ADC options enabled. Useful runtime signals are successful probe after reference-channel reads, nonzero absolute/ratiometric calibration `dev_info()` messages, raw reads from each configured child, and processed values for voltage, die temperature, thermistor, and XO therm channels. Device-tree tests should cover two-cell IIO references and invalid RSV/decimation rejection.
