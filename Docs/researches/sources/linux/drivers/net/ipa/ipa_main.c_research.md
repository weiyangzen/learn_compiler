# Research: sources/linux/drivers/net/ipa/ipa_main.c

## Purpose
`ipa_main.c` is the platform driver entry point and top-level lifecycle coordinator for the Qualcomm IPA driver. It validates platform data, initializes non-hardware and hardware subsystems, configures IPA registers/resources/endpoints, loads or waits for GSI firmware, performs setup requiring immediate commands, and tears everything down.

## Important APIs/Data Structures
Key public/internal APIs are `ipa_setup()`, `ipa_teardown()`, `ipa_config()`, `ipa_deconfig()`, `ipa_probe()`, and `ipa_remove()`. `enum ipa_firmware_loader` represents Device Tree driven GSI firmware loading policy: defer, AP/self, modem, skip, or invalid. `ipa_match[]` maps compatible strings to IPA version data. `ipa_pm_ops` from `ipa_power.c` is installed in the platform driver.

## Control Flow
Probe validates static assumptions, obtains `struct ipa_data`, resolves firmware loading policy, initializes interrupt and power objects, allocates `struct ipa`, maps registers and memory, initializes commands, GSI, endpoints, tables, and SMP2P. With runtime PM active, `ipa_config()` programs primitive hardware, shared memory, IPA interrupts, microcontroller config, endpoint availability, tables, resources, and modem SSR notifier.

If the modem loads GSI firmware, probe exits after config and waits for SMP2P setup-ready to call `ipa_setup()`. If AP/self loads firmware, `ipa_firmware_load()` loads MDT firmware into reserved memory and asks SCM to authenticate/reset. Setup then calls GSI setup, endpoint setup, enables command TX, initializes IPA memory and tables, enables exception RX, sets the default route, and starts QMI handshake setup.

Remove disables setup-ready IRQ, powers the device, stops the modem netdev if setup completed, tears down setup, deconfigures hardware subsystems, exits init-only subsystems, frees IPA, power, and interrupt objects.

## Dependencies
This file depends on nearly every IPA subsystem: registers, memory, commands, GSI, endpoints, tables, SMP2P, interrupts, microcontroller, QMI, modem, power, resources, sysfs groups, Device Tree matching, reserved memory, firmware loading, MDT loader, and SCM.

## Integration Points
The platform driver registers sysfs groups, PM ops, OF match data, probe/remove/shutdown hooks, and module metadata. `ipa_setup()` can be called from probe or the SMP2P setup-ready interrupt path.

## Risks
Lifecycle ordering is the central risk: config requires power but not GSI setup; setup requires GSI firmware and command endpoint; QMI must come after default route/exception endpoint setup. Error unwinding must match partial initialization. `ipa_remove()` intentionally leaks if modem stop repeatedly fails, avoiding unsafe unregister while state changes are in progress.

## Test/Build Signals
`ipa_validate_build()` provides compile-time assumptions for 32-bit size_t, AP EE ID, GSI limits, TLV limits, and aggregation granularity. Runtime logs include firmware loader errors, Device Tree resource failures, subsystem init failures, successful initialization/setup, and removal. Boot probing on supported compatibles is the primary integration signal.
