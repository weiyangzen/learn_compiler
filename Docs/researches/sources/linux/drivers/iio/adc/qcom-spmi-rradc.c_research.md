# Research: sources/linux/drivers/iio/adc/qcom-spmi-rradc.c

## Purpose

This file implements the Qualcomm PM660/PMI8998 Round Robin ADC as an IIO provider for battery ID, thermistors, USB/DC input voltage/current, die temperature, charger temperature, and GPIO voltage. It reads continuously updated RRADC registers and applies per-channel scale, offset, or custom post-processing.

## Important APIs/Data Structures

- `enum rradc_channel_id` enumerates the exposed logical channels.
- `struct rradc_channel` binds a label, data LSB register, status register, read size, optional trigger register/mask, and optional processed-value callback.
- `struct rradc_chip` stores device, PMIC revision data, conversion mutex, regmap/base, battery ID delay, and selected battery ID current.
- `rradc_chans[]` contains register metadata; `rradc_iio_chans[]` contains IIO channel specs and attribute masks.
- `rradc_get_fab_coeff()` selects charger-temperature coefficients based on PMIC subtype and fab ID.

## Control Flow

Probe gets parent regmap, base address, optional battery-ID settle delay, the PMIC revision/fab descriptor from `qcom_pmic_get()`, sets the IIO device name by PMIC subtype, and registers static channels. Reads take `conversion_lock`, prepare special conversions for battery ID, USB voltage, or die temperature when needed, verify status readiness, perform coherent double reads with retry, then decode the result. Battery ID reads enable the channel, trigger continuous mode, read 5/15/150 microamp paths, choose the first code in range, and store the current for resistance post-processing. Scale and offset callbacks compute IIO scale/offset from fixed hardware constants and fab-dependent charger coefficients.

## Dependencies

The driver depends on a parent regmap, SPMI PMIC revision service (`soc/qcom/qcom-spmi-pmic.h`), Linux units/math helpers, IIO core, and firmware compatibles `qcom,pm660-rradc` and `qcom,pmi8998-rradc`.

## Integration Points

It exposes standard IIO raw/scale/offset attributes to power-supply and thermal consumers. PMIC subtype/fab integration is required for charger temperature correctness. Some channels depend on external conditions such as cable presence; unavailable channels return `-ENODATA` rather than fabricated readings.

## Risks

The coherent read helper only logs when retry count is exceeded and then returns the last regmap status, so stale/incoherent data may still propagate if the final status is zero. Battery ID depends on settle timing and selected current path; wrong `qcom,batt-id-delay-ms` can cause misclassification. Fab coefficient lookup returns `-EINVAL` for unsupported PMIC/fab combinations, which disables scale/offset for charger-temperature related paths. The source snapshot includes duplicated declarations and duplicated error-check lines in several helpers, which are build signals to review.

## Test/Build Signals

Build with Qualcomm SPMI PMIC revision support and IIO. Runtime tests should cover PM660 and PMI8998 coefficient selection, raw reads for ready and not-ready channels, battery ID current-path selection, scale/offset attributes for skin/die/charger temperatures and input voltage/current, and continuous-mode trigger cleanup after failures.
