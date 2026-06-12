# Research: sources/linux/drivers/input/misc/atc260x-onkey.c

## Purpose
This file implements the power-key input driver for Actions Semi ATC2603C and ATC2609A PMICs. It configures PMIC on/off key interrupt bits, reports `KEY_POWER`, simulates release detection by polling through delayed work, and optionally configures long-press reset timing.

## Important APIs and Data Structures
`struct atc260x_onkey_params` abstracts register addresses and bit masks for ATC2603C versus ATC2609A. `struct atc260x_onkey` stores the parent MFD pointer, parameter table, input device, delayed work, and IRQ.

Key functions are `atc2603x_onkey_hw_init()`, `atc260x_onkey_irq()`, `atc260x_onkey_query()`, `atc260x_onkey_work()`, input open/close callbacks, and `atc260x_onkey_probe()`.

## Control Flow
Probe reads the parent `reset-time-sec` property. Missing property leaves hardware defaults, zero disables reset, and values 6 through 12 seconds select a reset time. It selects the parameter table by PMIC type, allocates an input device, requests the IRQ, disables it until input open, registers the input device, programs hardware interrupt/reset bits, and enables wakeup.

On IRQ, the driver disables key press interrupts, reports `KEY_POWER` pressed, and calls `atc260x_onkey_query()`. Query reads the key-down status bit. If still down, it reschedules delayed work for 200 ms; if released, it reports key-up and clears pending events while re-enabling key press interrupts.

## Dependencies
The driver depends on the ATC260x MFD core, regmap, bitfield helpers, threaded IRQs, device properties, platform devices, and Linux input.

## Integration Points
It is a platform driver named `atc260x-onkey` under an ATC260x parent MFD. The input layer sees `atc260x-onkey` with `KEY_POWER`; PM wakeup is enabled for the platform device.

## Risks
The hardware only interrupts on assertion, so release depends on delayed work polling and correct key-down status semantics. IRQs are disabled until the input device is opened, which is intentional but can surprise tests that expect IRQs immediately after probe. Unsupported PMIC variants fail probe.

## Test and Build Signals
Build requires ATC260x MFD register definitions. Runtime tests should cover ATC2603C and ATC2609A parameter selection, `reset-time-sec` parsing, press interrupt reporting, delayed release reporting, IRQ enable/disable on input open/close, and wakeup behavior.
