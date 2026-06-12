# Research: sources/linux/drivers/input/misc/pmic8xxx-pwrkey.c

## Purpose
Qualcomm PMIC8xxx power-key input driver. It exposes the PMIC power button as `KEY_POWER`, configures debounce/pull-up behavior, supports wakeup from suspend, and programs PM8058/PM8921 shutdown-versus-restart behavior.

## Important APIs/Data Structures
`struct pmic8xxx_pwrkey` stores the press IRQ, parent `regmap`, and chip-specific shutdown callback. The input side uses `devm_input_allocate_device()`, `input_set_capability(EV_KEY, KEY_POWER)`, and two IRQ handlers for press/release. PMIC programming is through `regmap_read()`, `regmap_write()`, and `regmap_update_bits()` against PON, sleep-control, and PM8058 regulator registers.

## Control Flow
Probe reads `debounce` and `pull-up` device-tree properties, validates the delay range, obtains the parent regmap, configures `PON_CNTL_1`, registers rising-trigger press/release IRQs, registers the input device, and enables device wakeup. Press and release IRQs report `KEY_POWER` down/up. Suspend/resume toggles IRQ wake for the press IRQ. Shutdown detects `SYSTEM_RESTART`, runs the matched chip shutdown callback, then updates PON control bits so PS_HOLD low produces reset or shutdown.

## Dependencies
Depends on platform device enumeration, OF compatible data (`qcom,pm8058-pwrkey`, `qcom,pm8921-pwrkey`), parent MFD regmap access, IRQ resources ordered as release then press, and Linux input/PM helpers.

## Integration Points
Integrates with the PMIC MFD parent through regmap, with system poweroff/restart through the platform driver's `.shutdown`, and with suspend wake policy through `device_init_wakeup()`.

## Risks
Incorrect debounce units or IRQ ordering can invert behavior. PM8058 shutdown code touches regulator banks and ignores some helper return values during rail pulldown setup, so board-specific PMIC differences are risky. Bad regmap data can affect reset/shutdown semantics.

## Test/Build Signals
Build signal is the platform driver and OF match table compiling with regmap/input support. Runtime checks are successful PON writes, input events for press/release, wake from suspend, and distinct shutdown versus restart behavior on PM8058/PM8921 boards.
