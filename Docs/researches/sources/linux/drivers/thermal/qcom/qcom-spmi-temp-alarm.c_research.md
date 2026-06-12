# Research: sources/linux/drivers/thermal/qcom/qcom-spmi-temp-alarm.c

## Purpose
`qcom-spmi-temp-alarm.c` exposes Qualcomm QPNP SPMI PMIC temperature alarm hardware as a thermal zone. It supports gen1, gen2, gen2 TEMP_DAC, and TEMP_LITE variants, optionally reads an ADC for real temperature, and otherwise estimates temperature from over-temperature stages.

## Important APIs and Data Structures
`struct spmi_temp_alarm_data` selects thermal ops, threshold sync/configuration callbacks, temperature maps, and stage-reading function. `struct qpnp_tm_chip` stores parent regmap, base, ADC channel, subtype/revision data, thermal zone, threshold map, current stage/temp, mutex, and policy flags. Thermal ops include `qpnp_tm_get_temp()` plus variant-specific `.set_trip_temp` handlers.

## Control Flow
Probe gets the parent regmap, `reg` base, IRQ, optional `thermal` IIO channel, reads type/subtype/digital revision registers, selects variant data, syncs default thresholds and initial stage, registers the thermal zone before hardware init so trip points can be read, configures trip thresholds, enables the alarm module, adds hwmon, requests the IRQ, and triggers an initial thermal update. Temperature reads return a default before init, use IIO if present, or update an estimated stage-based temperature under lock. IRQ handling simply updates the thermal zone.

## Dependencies
The driver depends on SPMI parent regmap, OF platform data, optional IIO ADC channel, thermal OF trip iteration, mutexes, bitfield helpers, and PMIC alarm register definitions.

## Integration Points
It matches `qcom,spmi-temp-alarm`. Thermal zone trips influence shutdown threshold registers or TEMP_DAC/TEMP_LITE thresholds. PMIC IRQs signal threshold crossings. Optional ADC integration makes reported temperatures real rather than stage-estimated.

## Risks
Without ADC, temperature is inferred from discrete hardware stages plus hysteresis and can be coarse. Some gen2 revisions require stage 2 shutdown to remain enabled; clearing it incorrectly can cause repeated fault behavior. TEMP_LITE trip 1 is software-only and has no register. Trip thresholds must be strictly increasing for programmable variants. Register maps differ by subtype and revision, so variant detection is critical.

## Test and Build Signals
Build coverage requires `CONFIG_QCOM_SPMI_TEMP_ALARM`, SPMI regmap, IIO, and thermal OF. Runtime success includes valid type/subtype reads, threshold initialization, thermal zone registration, alarm module enablement, hwmon exposure, and IRQ-driven updates. Failure signals include invalid PMIC type/subtype, failed threshold init, invalid trip temperatures, missing regmap/base/IRQ, and IIO probe deferral.
