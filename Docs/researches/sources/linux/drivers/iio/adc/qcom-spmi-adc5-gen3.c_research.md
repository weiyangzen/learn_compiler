# Research: sources/linux/drivers/iio/adc/qcom-spmi-adc5-gen3.c

## Purpose

This file implements Qualcomm SPMI ADC5 Gen3 as an IIO ADC provider and exports Gen3 helper APIs for the related thermal-monitor auxiliary device. It supports immediate ADC conversions from SDAM registers, channel parsing from firmware, hardware-calibrated scaling, and threshold-monitor event delegation to an auxiliary TM device.

## Important APIs/Data Structures

- `struct adc5_channel_prop` wraps `struct adc5_channel_common_prop`, records whether the channel is used for ADC-TM, and links back to the owning chip.
- `struct adc5_chip` owns device data, SDAM base/IRQ records, IIO channel arrays, conversion completion, mutex, channel table data, and auxiliary TM state.
- Exported namespace `QCOM_SPMI_ADC5_GEN3` functions include `adc5_gen3_read()`, `adc5_gen3_write()`, `adc5_gen3_update_dig_param()`, `adc5_gen3_poll_wait_hs()`, `adc5_gen3_status_clear()`, `adc5_gen3_get_scaled_reading()`, `adc5_gen3_therm_code_to_temp()`, and TM notifier registration/locking helpers.
- `adc5_gen3_chans_pmic[]` defines supported Gen3 channels, IIO types, prescale indices, and scale functions.

## Control Flow

Probe obtains the parent regmap, reads all `reg` entries as SDAM base addresses, maps one IRQ per SDAM, requests the VADC SDAM IRQ, parses child channel nodes, optionally creates an auxiliary `adc5_tm_gen3` device for channels marked `qcom,adc-tm`, then registers the IIO device. A read waits for the PBS handshake to become ready, programs SID, conversion request channel, timing, digital parameters, fast averaging, AMUX channel, and settle delay, starts conversion, waits up to 501 ms for IRQ completion, reads little-endian channel data, scales via `qcom_adc5_hw_scale()`, and clears EOC status. The ISR handles conversion faults, completes immediate CHAN0 conversions, reads thermal monitor high/low status, and invokes the registered auxiliary TM handler.

## Dependencies

The driver depends on a parent regmap, platform IRQs for all SDAMs, `linux/iio/adc/qcom-adc5-gen3-common.h`, common VADC scaling helpers, the auxiliary bus, fwnode properties, and bitfield helpers. It imports/exports the `QCOM_SPMI_ADC5_GEN3` namespace and matches `qcom,spmi-adc5-gen3`.

## Integration Points

IIO clients use processed reads and fwnode xlate with virtual `sid << 8 | channel` IDs. The thermal monitor driver uses exported read/write, lock, scaling, and notifier APIs through the auxiliary device. Channel child nodes control ADC-TM participation with `qcom,adc-tm`; the driver enforces a TM-channel limit based on available SDAM status bits.

## Risks

Gen3 conversion sequencing depends on PBS handshake timing and SDAM status clearing; missed clears can block later reads or TM events. The IRQ handler requires `adc->handler` to be registered before TM status bits arrive, otherwise TM events are logged but not processed. The source snapshot shows duplicated statements such as a repeated `return ret;` after handshake failure and repeated `index++` in channel parsing; these are suspicious and should be treated as build or channel-indexing review points.

## Test/Build Signals

Build should include the Gen3 common header provider, IIO, regmap, auxiliary bus, and the matching TM consumer if threshold monitoring is used. Runtime tests should cover processed reads, multiple SID/channel fwnode references, timeout behavior when IRQs are absent, EOC clear after successful reads, auxiliary device creation only when `qcom,adc-tm` channels exist, and TM interrupt dispatch through the registered notifier.
