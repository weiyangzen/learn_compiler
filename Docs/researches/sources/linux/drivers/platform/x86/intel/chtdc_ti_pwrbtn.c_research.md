# Research: sources/linux/drivers/platform/x86/intel/chtdc_ti_pwrbtn.c

## Purpose
This module exposes the power button on Cherry Trail Dollar Cove TI PMIC systems as a Linux input device and configures the IRQ as a wake source.

## Important APIs/Data Structures
The driver uses PMIC register `CHTDC_TI_SIRQ_REG` and bit `SIRQ_PWRBTN_REL` to detect release versus press. It allocates an `input_dev` with `EV_KEY/KEY_POWER` capability and stores the parent PMIC regmap as device driver data.

## Control Flow
Probe gets the platform IRQ, allocates and registers the input device, stores the regmap, requests a threaded IRQ, initializes wakeup, and assigns the wake IRQ. The IRQ handler reads the SIRQ register and reports `KEY_POWER` pressed when the release bit is clear. Remove clears the wake IRQ and disables device wakeup.

## Dependencies
The driver depends on an `INTEL_SOC_PMIC_CHTDC_TI` parent exposing a regmap, platform IRQ resources, input core, and PM wakeirq helpers.

## Integration Points
It binds to platform ID `chtdc_ti_pwrbtn`. Userspace receives standard power-key input events, and system suspend logic can use the PMIC IRQ as a wake source.

## Risks
If regmap reads fail, the interrupt is still treated as handled, potentially hiding PMIC communication failures. Input registration occurs before IRQ request, so failures after registration rely on devm cleanup.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_CHTDC_TI_PWRBTN`. Runtime signals include an input device named after the platform device, correct press/release events, and wake from suspend through the configured IRQ.
