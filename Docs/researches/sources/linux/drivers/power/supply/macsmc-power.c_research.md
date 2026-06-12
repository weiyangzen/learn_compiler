# Research: sources/linux/drivers/power/supply/macsmc-power.c

## Purpose
This file implements Apple SMC battery and AC power management for Apple Silicon systems. It exposes battery telemetry, AC adapter state, charge-behaviour controls, capacity-level logic, and critical battery shutdown handling from SMC keys.

## Important APIs and Data Structures
`struct macsmc_power` stores device and `apple_smc` handles, mutable AC and battery descriptors, registered supplies, battery identity strings, detected feature flags, cell count, nominal voltage, notifier block, critical-work item, and shutdown guard flags.

Battery properties are built dynamically depending on available SMC keys. Fundamental properties include status, presence, voltage/current/power, capacity, capacity level, temperature, cycle count, health, scope, model, serial, and manufacture date. Extended properties expose charge, energy, time-to-empty/full, voltage limits, and charge-current/voltage values. `CHARGE_BEHAVIOUR` is writable when supported by SMC keys.

AC properties are also dynamic and can include online, input power limit, voltage, and input current limit.

## Control Flow
`macsmc_power_probe()` gets parent SMC data, allocates state, initializes critical work, detects battery and AC presence from fundamental keys, builds property arrays, detects charge-control feature support, resets charge-inhibit/force-discharge flags to auto, reads identity strings and cell count, registers available supplies, and registers an SMC event notifier.

`macsmc_battery_get_status()` combines charger present/capable keys, input current, full flags, charge-limit keys, and inhibit flags to classify charging, full, discharging, or not charging. `macsmc_battery_set_charge_behaviour()` writes the appropriate SMC key for auto, inhibit charge, or force discharge.

`macsmc_power_event()` responds to predicted SMC event IDs by sending power-supply changes or scheduling critical-work. `macsmc_power_critical_work()` triggers hardware-protection shutdown on dangerously low voltage and orderly poweroff on critical empty flags.

## Dependencies
The driver depends on the Apple SMC MFD API, platform bus, notifier chains, workqueues, reboot/poweroff helpers, dynamic power-supply descriptors, and SMC key availability.

## Integration Points
The platform ID is `"macsmc-power"`, and source-local registration uses `module_platform_driver(macsmc_power_driver)`. It registers with `smc->event_handlers` and uses many SMC keys as the hardware ABI.

## Risks
Many event IDs are described as predicted, so notification coverage may be incomplete. Energy values are approximated from a fixed nominal 3.8 V per cell because the SMC lacks direct nominal-energy data. Probe resets several charge-control SMC flags, which intentionally changes firmware state to auto behavior. Critical shutdown code must avoid duplicate shutdown attempts while still escalating from orderly to emergency shutdown.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, `MODULE_DEVICE_TABLE(platform, ...)`, and module metadata. Runtime signals include dynamic registration of battery and/or AC supplies, readable identity and telemetry keys, writeable `CHARGE_BEHAVIOUR` only when supported, notifier-triggered uevents, and shutdown work scheduling on critical events. No local tests are present.
