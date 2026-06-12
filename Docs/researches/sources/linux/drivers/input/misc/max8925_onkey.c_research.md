# Research: sources/linux/drivers/input/misc/max8925_onkey.c

## Purpose
`max8925_onkey.c` is a platform input driver for the MAX8925 ONKEY block. It reports power-key state changes and enables hard-reset behavior after key interrupts.

## Important APIs/Data Structures
`struct max8925_onkey_info` stores the input device, PMIC I2C client, device pointer, and two IRQs. Register constants include `SW_INPUT` for ON/OFF status, `HARDRESET_EN`, and `PWREN_EN`.

## Control Flow
Probe gets two platform IRQs, allocates state and input, stores the parent PMIC I2C client, requests threaded handlers for down and up interrupts, registers the input device, stores driver data, and enables device wakeup. The IRQ handler reads `MAX8925_ON_OFF_STATUS`, reports `KEY_POWER` according to `SW_INPUT`, syncs, logs state, and sets `HARDRESET_EN` in `MAX8925_SYSENSEL`. Suspend and resume update the parent chip's `wakeup_flag` bits for both IRQs when wakeup is allowed.

## Dependencies
The driver depends on the MAX8925 MFD parent, MAX8925 register helpers, platform IRQ resources, I2C, input, and PM sleep callbacks.

## Integration Points
It integrates with the input subsystem as `KEY_POWER`, with the parent MFD's wakeup flag bookkeeping, and with PMIC register access over the parent's I2C client.

## Risks
Both IRQs share the same handler and derive state from the status register, so stale or failed status reads can misreport key state; read errors are not explicitly checked. The handler always enables hard reset, which is a policy side effect beyond input reporting. Platform IRQ ordering must match down/up resources. Suspend wake behavior depends on the parent chip honoring `wakeup_flag`.

## Test/Build Signals
Build should include MAX8925 MFD, I2C, platform, and input support. Runtime checks should cover both IRQ resources, correct `KEY_POWER` state from `SW_INPUT`, hard-reset bit programming, input registration, and wakeup flag changes across suspend/resume.
