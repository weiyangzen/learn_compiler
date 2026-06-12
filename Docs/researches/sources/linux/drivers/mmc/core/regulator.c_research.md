# Research: sources/linux/drivers/mmc/core/regulator.c

## Purpose
`regulator.c` provides MMC helper functions for VMMC/VQMMC/VQMMC2 regulator discovery, OCR voltage programming, signal-voltage switching, VQMMC enable/disable balancing, and VMMC undervoltage notification handling.

## Important APIs and Data Structures
- Exported helpers include `mmc_regulator_set_ocr()`, `mmc_regulator_set_vqmmc()`, `mmc_regulator_set_vqmmc2()`, `mmc_regulator_get_supply()`, `mmc_regulator_enable_vqmmc()`, and `mmc_regulator_disable_vqmmc()`.
- Undervoltage helpers include `mmc_undervoltage_workfn()`, `mmc_regulator_register_undervoltage_notifier()`, and `mmc_regulator_unregister_undervoltage_notifier()`.
- Internal helpers convert OCR bits to voltage ranges, derive OCR masks from regulator-supported voltages, and set voltage only when supported.
- State is stored in `struct mmc_host` fields such as `supply`, `ocr_avail`, `regulator_enabled`, `vqmmc_enabled`, and `undervoltage`.

## Control Flow
- `mmc_regulator_get_supply()` obtains optional `vmmc`, `vqmmc`, and `vqmmc2` regulators. It returns probe deferral for unavailable regulators that defer, and updates `mmc->ocr_avail` from VMMC-supported voltages when possible.
- `mmc_regulator_set_ocr()` converts the selected OCR bit into a voltage range, programs VMMC, enables it if not already enabled, or disables it when `vdd_bit` is zero.
- `mmc_regulator_set_vqmmc()` maps `ios->signal_voltage` to 1.2 V, 1.8 V, or a 3.3 V range near VMMC with fallback to the full SD specification range.
- `mmc_regulator_set_vqmmc2()` currently handles UHS-II-style 1.8 V VQMMC2 programming.
- Undervoltage notification registers a regulator notifier on VMMC. On `REGULATOR_EVENT_UNDER_VOLTAGE`, it sets `host->undervoltage` under the host lock and queues high-priority work.
- `mmc_undervoltage_workfn()` recovers the containing host and calls `mmc_handle_undervoltage(host)`.

## Dependencies
- Uses Linux regulator consumer APIs, workqueues, device logging, log2 helpers, and MMC host/core helpers.
- `CONFIG_REGULATOR` gates regulator voltage calculations and exported voltage-switch helpers; fallback `mmc_regulator_get_ocrmask()` returns zero when regulator support is absent.
- Undervoltage path depends on host/core `mmc_handle_undervoltage()`, which reaches the bus op implemented in `mmc.c`.

## Integration Points
- Host drivers call these helpers from probe and `set_ios()`/signal-voltage-switch paths.
- Core attach voltage selection depends on `mmc->ocr_avail` populated from VMMC.
- Undervoltage notifier is registered when a card supporting graceful shutdown is attached and integrates with emergency suspend/removal in `mmc.c`.
- VQMMC enable/disable helpers help host drivers balance IO-supply power.

## Risks
- OCR bit to voltage conversion ignores a return value in `mmc_regulator_set_ocr()`; invalid `vdd_bit` inputs can leave voltage bounds uninitialized if callers violate assumptions.
- Returning positive `1` from "already at target voltage" is intentional; callers must treat non-negative as success.
- Under-voltage handling is asynchronous and one-shot guarded by `host->undervoltage`; missed unregister/cancel can race card removal.
- Incorrect VQMMC voltage ranges can cause failed UHS/DDR/HS200/HS400 negotiation or hardware stress.

## Test and Build Signals
- Build requires regulator APIs for full functionality and must also compile with `CONFIG_REGULATOR` disabled.
- Runtime signals include OCR mask discovery logs, successful VMMC/VQMMC enable and voltage switch, and high-priority undervoltage work invoking MMC graceful shutdown.
- Failure signals include probe deferral, regulator set/enable error logs, and VQMMC `-EINVAL` when supplies or voltage modes are unsupported.
