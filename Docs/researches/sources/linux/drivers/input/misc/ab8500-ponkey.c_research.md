# Research: sources/linux/drivers/input/misc/ab8500-ponkey.c

## Purpose

This file implements the ST-Ericsson AB8500 power-on key input driver. It reports separate falling and rising PMIC interrupts as `KEY_POWER` press and release events.

## Important APIs/Data Structures

- `struct ab8500_ponkey` stores the input device, parent AB8500 device, and the press/release IRQ numbers.
- `ab8500_ponkey_handler()` maps `ONKEY_DBF` to press and `ONKEY_DBR` to release.
- `ab8500_ponkey_probe()` gets named IRQs, allocates input state, requests both IRQs, and registers input.
- `ab8500_ponkey_match` provides OF matching for `stericsson,ab8500-ponkey`.

## Control Flow

Probe obtains parent AB8500 data, looks up `ONKEY_DBF` and `ONKEY_DBR`, allocates state and input device, sets input name and parent, enables `KEY_POWER`, requests both IRQs with `devm_request_any_context_irq()`, and registers the input device. The shared handler compares the incoming IRQ number to stored press/release IRQs, reports the corresponding key state, syncs input, and returns handled.

## Dependencies

The driver depends on the AB8500 MFD core, named platform IRQ resources, OF matching, managed input allocation, and Linux input core.

## Integration Points

It binds as platform driver `ab8500-poweron-key`, selected by `CONFIG_INPUT_AB8500_PONKEY`, and exposes input name `AB8500 POn(PowerOn) Key`.

## Risks

Correct behavior depends on IRQ resource naming and polarity. There is no explicit wakeup configuration in this file. The handler does nothing for unexpected IRQ numbers but still syncs and returns handled.

## Test/Build Signals

Signals include successful lookup of both named IRQs, input registration, press event on `ONKEY_DBF`, release event on `ONKEY_DBR`, and correct binding under the AB8500 MFD child.
