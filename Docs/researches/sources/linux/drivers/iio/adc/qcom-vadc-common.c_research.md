# Research: sources/linux/drivers/iio/adc/qcom-vadc-common.c

## Purpose

This file provides shared Qualcomm VADC/ADC5 scaling, lookup-table interpolation, and device-tree value translation helpers used by several Qualcomm ADC drivers. It does not register an IIO device; it exports conversion functions for raw ADC codes, temperatures, voltages, prescale ratios, decimation, averaging, and hardware settle selectors.

## Important APIs/Data Structures

- `struct vadc_map_pt` represents lookup-table points for voltage/resistance-to-temperature and temperature-to-voltage mappings.
- Lookup tables cover 100k thermistors, 1.875 V reference variants, ADC7 resistance thermistors, and ADC7 die temperature.
- `adc5_prescale_ratios[]` maps prescale indices to numerator/denominator pairs.
- `scale_adc5_fn[]` dispatches hardware-calibrated ADC5 scale types to implementation functions.
- Exported APIs include `qcom_vadc_scale()`, `qcom_adc5_hw_scale()`, `qcom_adc5_prescaling_from_dt()`, `qcom_adc5_hw_settle_time_from_dt()`, `qcom_adc5_avg_samples_from_dt()`, `qcom_adc5_decimation_from_dt()`, `qcom_vadc_decimation_from_dt()`, `qcom_adc_tm5_temp_volt_scale()`, and `qcom_adc_tm5_gen2_temp_res_scale()`.

## Control Flow

Legacy VADC scaling first applies calibration graph math to raw code, optionally treats the graph as absolute, applies prescale, and maps to voltage, thermistor temperature, die temperature, or charger temperature. ADC5 hardware-calibrated scaling converts raw code directly through the full-scale code and fixed 1.875 V reference, then applies prescale and type-specific formulas. Thermistor conversions use linear interpolation between sorted table points and clamp to table endpoints. Firmware translators scan supported arrays or validate powers of two and return register selector indices.

## Dependencies

The file depends on kernel fixed-point interpolation, 64-bit division helpers, units conversion, log2 helpers, and public Qualcomm ADC headers. It exports symbols used by `qcom-spmi-vadc.c`, `qcom-pm8xxx-xoadc.c`, `qcom-spmi-adc5.c`, and `qcom-spmi-adc5-gen3.c`.

## Integration Points

This is the scaling contract for multiple Qualcomm ADC provider drivers and the ADC thermal-monitor code. Device-tree properties such as `qcom,pre-scaling`, `qcom,decimation`, `qcom,avg-samples`, and hardware settle times are validated here or through tables passed into these helpers. Thermal monitor threshold conversion uses the inverse temperature-to-code helpers.

## Risks

Prescale indices are trusted by scale callers, so invalid or unsupported table indices in callers can index out of bounds. Lookup tables require monotonic ordering in the expected direction; changing a table can silently affect interpolation. ADC5 code clamps codes above `VADC5_MAX_CODE` to zero for low-voltage behavior, which is intentional but can mask hardware anomalies. Scale type validation exists for ADC5 hardware-calibrated paths but legacy `qcom_vadc_scale()` returns `-EINVAL` only for default fallthrough.

## Test/Build Signals

Build signals are symbol resolution from all Qualcomm ADC drivers and any ADC-TM users. Unit-style validation should cover table endpoint clamping, interpolation, invalid prescale/settle/decimation/average values, ADC5 voltage and temperature conversions, and inverse thermal threshold conversions for TM5 and Gen2 paths.
