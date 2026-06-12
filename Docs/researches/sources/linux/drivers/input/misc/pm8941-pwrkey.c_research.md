# Research: sources/linux/drivers/input/misc/pm8941-pwrkey.c

## Purpose
This file implements Qualcomm PM8941-family PON power-key and resin input handling. It supports multiple PON generations, reports configured key codes from real-time status bits, configures pull-up and debounce where supported, handles wakeup, and optionally programs PS_HOLD reset behavior through a reboot notifier.

## Important APIs/Data Structures
`struct pm8941_data` captures per-compatible behavior: status bit, pull-up bit, input name/phys, debounce support, PS_HOLD poweroff support, PON_PBS presence, and default wakeup. `struct pm8941_pwrkey` stores device, IRQ, base addresses, regmap, input, revision/subtype, reboot notifier, key code, software debounce timing, last status, and the data descriptor.

## Control Flow
`pm8941_pwrkey_probe()` reads the `debounce` property with default 15625 us, validates range, reads `bias-pull-up`, obtains the parent or grandparent regmap, reads base `reg` addresses, gets IRQ, reads revision/subtype, reads optional `linux,code`, allocates input, configures hardware debounce and software debounce, sets pull-up if supported, requests the threaded IRQ, registers input, registers the reboot notifier if supported, and enables device wakeup.

`pm8941_pwrkey_irq()` applies software debounce windows, reads `PON_RT_STS`, masks the variant status bit, starts a debounce window on release, synthesizes a press if a release arrives without a prior press, reports the key state, and syncs. `pm8941_reboot_notify()` selects shutdown, warm reset, or hard reset PS_HOLD type and toggles the PS_HOLD enable bit with the required delay. Suspend/resume enable or disable IRQ wake when configured.

## Dependencies
The driver depends on OF address parsing, parent regmap access, platform IRQs, input core, reboot notifier APIs, ktime/debounce helpers, log2 calculation, and PM sleep helpers. It matches `qcom,pm8941-pwrkey`, `qcom,pm8941-resin`, `qcom,pmk8350-pwrkey`, and `qcom,pmk8350-resin`.

## Integration Points
Device-tree supplies `reg`, optional second PON_PBS `reg`, `debounce`, `linux,code`, `bias-pull-up`, and `wakeup-source`. User space sees one input device per PON key/resin node. System reboot/poweroff behavior can be affected through the registered notifier on supported generations.

## Risks
The driver must handle several PON layout variants; wrong compatible or reg addresses can break debounce/status handling. Software debounce derives timing from hardware fields and may ignore rapid legitimate transitions. The synthetic press-on-release behavior prevents stuck releases but can create an extra press event in unusual IRQ ordering. Reboot notifier register writes are logged but cannot stop reboot.

## Test/Build Signals
Build hooks are `MODULE_DEVICE_TABLE(of, pm8941_pwr_key_id_table)` and `module_platform_driver(pm8941_pwrkey_driver)`. Testing should cover all compatible descriptors, debounce validation/programming, PON_PBS optional base, pull-up configuration, press/release and synthetic press path, wakeup suspend/resume, reboot notifier reset-type selection, and remove notifier unregister.
