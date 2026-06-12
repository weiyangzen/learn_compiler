# Research: sources/linux/drivers/acpi/sleep.c

## Purpose
Implements ACPI system sleep, suspend-to-idle, hibernation, and ACPI-based power-off/restart preparation. It translates Linux PM callbacks into ACPI sleep-state preparation, wake-device handling, firmware vector setup, EC/GPE quiescing, and resume restoration.

## Important APIs/data structures
- Global state:
  - `sleep_states[]`, `acpi_no_s5`, `acpi_target_sleep_state`, `pwr_btn_event_pending`
  - quirk flags `nvs_nosave`, `nvs_nosave_s3`, `old_suspend_ordering`, `ignore_blacklist`
- PM entry points:
  - `acpi_sleep_init()`
  - `acpi_s2idle_begin()`, `acpi_s2idle_prepare()`, `acpi_s2idle_wake()`, `acpi_s2idle_restore()`, `acpi_s2idle_end()`
  - exported `acpi_target_system_state()`
- PM ops objects:
  - `platform_suspend_ops` variants
  - `platform_s2idle_ops`
  - `platform_hibernation_ops` variants
  - syscore save/restore ops for `ACPI_BITREG_BUS_MASTER_RLD`
- DMI quirk table `acpisleep_dmi_table[]`

## Control flow
- Initialization:
  - `acpi_sleep_init()` applies DMI-based quirks, records supported S-states, installs suspend/s2idle/hibernate ops, registers sys-off handlers for S5 if available, logs supported states, and registers a reboot notifier so `_TTS(S5)` runs on reboot paths too.
- Common suspend preparation:
  - `acpi_pm_start()` sets `acpi_target_sleep_state`, executes `\_TTS`, and acquires `acpi_scan_lock`.
  - `acpi_sleep_prepare()` optionally programs the firmware waking vector for S3, logs the target state, enables wakeup devices, and runs ACPICA sleep-state prep.
  - `acpi_pm_pre_suspend()` freezes GPE/EC activity and saves NVS.
- Suspend path:
  - `acpi_suspend_begin()` validates state support, allocates NVS storage if needed, sets firmware-assisted suspend mode for S3, and calls `acpi_pm_start()`.
  - `acpi_pm_prepare()` then runs ACPI prep and pre-suspend quiescing.
  - `acpi_suspend_enter()` executes the actual S1 or S3 transition, handles firmware-resume bookkeeping, re-enables SCI and GPE state on wake, captures fixed power-button wake information, restores NVS, and unblocks EC transactions.
  - `acpi_pm_finish()` disables wake devices, leaves the ACPI sleep state, clears the waking vector, resumes power resources, and emits a delayed userspace wake event for fixed power button wakes.
- s2idle path:
  - `acpi_s2idle_prepare()` arms SCI wake, enables wakeup devices, switches GPEs to wake configuration, and marks `s2idle_wakeup = true`.
  - `acpi_s2idle_wake()` loops while wakeups are pending, distinguishing unrelated wakeups, fixed events, custom SCI sharers, and EC/non-EC GPE wake cases, with SCI rearming when needed.
  - `acpi_s2idle_restore()` drains pending ACPI/EC work, restores runtime GPE configuration, disables S0 wake devices, and drops SCI wake configuration.
- Hibernation path:
  - `acpi_hibernation_begin()` allocates NVS storage if enabled, marks firmware suspend mode, and starts ACPI S4 transition state.
  - `acpi_hibernation_enter()` enters S4 and returns only on failure or resume path.
  - `acpi_hibernation_leave()` re-enables ACPI if necessary, restores control registers and NVS, compares FACS hardware signatures, and unblocks the EC.
- Power-off/restart prep:
  - `acpi_power_off_prepare()` runs S5 preparation and disables GPEs.
  - `acpi_power_off()` disables local IRQs and enters S5.

## Dependencies
- ACPICA sleep APIs: `acpi_get_sleep_type_data()`, `acpi_enter_sleep_state_prep()`, `acpi_enter_sleep_state()`, `acpi_leave_sleep_state()`, `acpi_leave_sleep_state_prep()`, FACS table access.
- Helpers declared in `sleep.h` and implemented elsewhere: wake-device enable/disable, power-resource resume, waking vector programming.
- Utilities from sibling ACPI code such as `acpi_execute_simple_method()`, `acpi_dev_get_first_match_dev()`, and scan lock helpers.
- Linux PM core interfaces for suspend, s2idle, hibernation, sys-off, syscore, and reboot notifier registration.
- DMI-based platform quirk handling.

## Integration points
- Exposes the ACPI-specific PM backend consumed by the Linux PM core.
- Shares `acpi_scan_lock` with enumeration code to block namespace changes during transitions.
- Uses ACPI wake-device bookkeeping populated by scan-time `_PRW` parsing.
- Supplies externally visible sleep policy signals such as `acpi_no_s5`, `acpi_sleep_default_s3`, and `acpi_s2idle_wakeup()`.

## Risks
- Firmware ordering quirks are significant; the code supports old and new suspend ordering because some platforms break otherwise.
- NVS save/restore policy is platform-sensitive and can trade correctness against suspend latency.
- Wake-source attribution in s2idle is heuristic and intertwined with SCI/GPE/EC behavior; regressions can cause false wakeups or missed wakes.
- S5 is optional on some platforms; callers must respect `acpi_no_s5`.
- Resume path correctness depends on low-level architecture hooks and firmware waking vector setup.

## Test/build signals
- Build signals:
  - large portions gated by `CONFIG_ACPI_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_PM_SLEEP`, and `CONFIG_HIBERNATION`.
  - installs PM ops rather than registering a device driver, so boot/runtime PM behavior is the main validation path.
- Runtime signals:
  - logs supported `Sx` states, preparation/wakeup messages, SCI wake setup failures, and FACS hardware-signature mismatches.
  - fixed power-button wakes are converted into PM wakeup events on the `PWRF` ACPI device.
