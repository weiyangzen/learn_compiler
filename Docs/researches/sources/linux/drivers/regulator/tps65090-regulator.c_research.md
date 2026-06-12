# Research: sources/linux/drivers/regulator/tps65090-regulator.c

## Purpose
This file implements the regulator child driver for the TPS65090 PMIC. It registers fixed DCDC rails, FET load switches, and fixed LDO descriptions, with special retry logic for unreliable FET enables and optional external control GPIOs for DCDC rails.

## Important APIs and Data Structures
- `struct tps65090_regulator` stores per-rail descriptor, registered regulator device, overcurrent wait setting, and device pointer.
- Static `tps65090_regulator_desc[]` defines DCDC1, DCDC2, DCDC3, FET1-FET7, LDO1, and LDO2.
- `tps65090_fet_enable()` and `tps65090_try_enable_fet()` implement power-good polling and repeated retries for FETs.
- `tps65090_parse_dt_reg_data()` builds platform data from `regulators` child nodes, including `ti,enable-ext-control`, external-control GPIOs, and `ti,overcurrent-wait`.

## Control Flow
Probe obtains parent MFD data and platform or OF regulator data, allocates per-rail state, and iterates over all TPS65090 regulators. For each rail it copies optional overcurrent wait configuration, handles DCDC external-control selection, prepares regulator config, transfers GPIO ownership to the regulator core when needed, registers the regulator, programs overcurrent wait if present, and enables external control when requested.

FET enable first sets the enable/power-good mask, polls for timeout completion, checks the power-good bit, and retries by disabling and re-enabling up to `MAX_FET_ENABLE_TRIES` when the failure is recoverable.

## Dependencies
- Parent TPS65090 MFD provides regmap and helper functions `tps65090_set_bits()` and `tps65090_clr_bits()`.
- GPIO descriptor framework for DCDC external-control pins.
- OF regulator matching or platform data for init data and per-rail settings.

## Integration Points
- Platform driver name and alias are `tps65090-pmic`.
- OF regulator names include `dcdc1`, `dcdc2`, `dcdc3`, `fet1` through `fet7`, `ldo1`, and `ldo2`.
- DCDC external control integrates with regulator core `ena_gpiod` when `ti,enable-ext-control` is set.

## Risks
- `tps65090_ext_control_ops` and `tps65090_ldo_ops` are empty, so externally controlled DCDCs and LDO descriptors expose limited framework behavior.
- FET enable can retry up to 1000 times with sleeps, which can create long enable latency on persistent hardware faults.
- The driver mutates static descriptor ops when external control is selected, which can affect later instances.
- Overcurrent wait values are only bounded by the bit mask write; invalid DT values above `MAX_OVERCURRENT_WAIT` can be truncated.

## Test and Build Signals
- Build with TPS65090 MFD, GPIO, OF, and regulator support.
- Probe tests should cover platform-data and OF parsing paths.
- Runtime tests should enable FET rails and confirm power-good handling and retry logging.
- External-control tests should verify GPIO ownership handoff and DCDC behavior for always-on, boot-on, and initially-off constraints.
