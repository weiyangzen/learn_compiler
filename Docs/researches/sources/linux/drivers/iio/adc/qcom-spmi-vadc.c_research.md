# Research: sources/linux/drivers/iio/adc/qcom-spmi-vadc.c

## Purpose

This file implements the Qualcomm SPMI PMIC VADC as an IIO voltage/temperature ADC provider. It supports firmware-defined channel lists, reference-point measurement for calibration graphs, raw ADC reads, and processed scaling through shared Qualcomm VADC helper code.

## Important APIs/Data Structures

- `struct vadc_channel_prop` stores channel ID, calibration type, decimation, prescale, settle time, averaging, scale function, and label.
- `struct vadc_priv` holds parent regmap/base, parsed channels, polling/IRQ state, completion, calibration graphs, and mutex.
- `vadc_chans[]` is a sparse table indexed by hardware channel number and defines channel type, default prescale, attribute mask, and scale function.
- `vadc_info` provides `read_raw`, `read_label`, and `fwnode_xlate`.
- Helper converters parse DT decimation, prescaling, settle time, and averaging into register selectors.

## Control Flow

Probe gets the parent regmap and peripheral base, checks ADC type/subtype/revision, parses child nodes into IIO channels, ensures mandatory reference channels are present, requests EOC IRQ or uses polling, resets the peripheral, measures absolute and ratiometric reference points, and registers IIO. A conversion locks the peripheral, programs mode/channel/digital/settle/average registers, enables the ADC, requests conversion, waits for EOC by interrupt plus status check or polling, clamps the 16-bit result to VADC min/max, disables the ADC, and unlocks. Processed reads use `qcom_vadc_scale()` with either absolute or ratiometric graph.

## Dependencies

The driver depends on a parent SPMI PMIC regmap, optional IRQ, fwnode child nodes, `dt-bindings/iio/qcom,spmi-vadc.h`, and shared `qcom-vadc-common`. Child nodes require `reg` and may provide `label`, `qcom,decimation`, `qcom,pre-scaling`, `qcom,hw-settle-time`, `qcom,avg-samples`, and `qcom,ratiometric`.

## Integration Points

It is an IIO provider to thermal, battery, charger, and board-specific consumers. Reference channels `VADC_REF_1250MV`, `VADC_REF_625MV` or spare buffered equivalent, `VADC_VDD_VADC`, and `VADC_GND_REF` must be present in firmware because they are used during probe calibration before normal consumers can read channels.

## Risks

Probe fails if mandatory reference nodes are absent or reference reads produce equal codes. Channel table gaps are reserved and should not be used by DT. The conversion timeout depends on averaging and microsecond constants, so changing averaging semantics can affect waits. The source snapshot shows duplicated struct fields and duplicated `if (ret)` tokens in `vadc_configure()`, which should be checked as build risks.

## Test/Build Signals

Build with IIO, Qualcomm SPMI PMIC regmap support, and `qcom-vadc-common`. Runtime validation should include successful calibration graph creation, raw and processed reads for voltage and thermistor channels, labels matching DT, polling fallback when IRQ is unavailable, and fwnode xlate lookup by hardware channel number.
