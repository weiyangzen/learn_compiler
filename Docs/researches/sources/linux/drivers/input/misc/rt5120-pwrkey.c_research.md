# Research: sources/linux/drivers/input/misc/rt5120-pwrkey.c

## Purpose
Richtek RT5120 power-key driver. It reports the PMIC power-key status bit as `KEY_POWER` on both press and release interrupts.

## Important APIs/Data Structures
`struct rt5120_priv` holds the parent regmap and input device. The status register is `RT5120_REG_INTSTAT`, and `RT5120_PWRKEYSTAT_MASK` is inverted to form the pressed state.

## Control Flow
Probe obtains parent regmap, named IRQs `pwrkey-press` and `pwrkey-release`, creates and registers an I2C-bus input device with `KEY_POWER`, then requests threaded IRQs for both interrupt names. The shared handler reads interrupt status, reports `KEY_POWER` as pressed when the status bit is clear, and syncs.

## Dependencies
Depends on a parent MFD regmap, named platform IRQ resources, OF match `richtek,rt5120-pwrkey`, and input core.

## Integration Points
Runs as an RT5120 platform child and relies on the parent interrupt controller/regmap. Userspace observes normal power-key input events.

## Risks
If `regmap_read()` fails, the IRQ returns `IRQ_NONE`, which may interact poorly with shared interrupt accounting. The input device is registered before IRQ requests, so probe failure after registration depends on devm cleanup.

## Test/Build Signals
Build requires regmap and RT5120 MFD definitions. Runtime validation is named IRQ lookup, status-bit polarity, evdev down/up transitions, and probe deferral behavior if the regmap is not ready.
