# Research: sources/linux/drivers/platform/x86/intel/bxtwc_tmu.c

## Purpose
This file implements Broxton Whiskey Cove PMIC Time Management Unit alarm wake support. It unmasks TMU wake/system alarms, acknowledges TMU alarm interrupts, and enables IRQ wake during suspend.

## Important APIs/Data Structures
`struct wcove_tmu` stores the platform IRQ, device, and parent PMIC regmap. Register constants identify TMU IRQ status, level-1 masks, second-level masks, and alarm bits. The platform ID is `bxt_wcove_tmu`.

## Control Flow
Probe retrieves the parent `intel_soc_pmic` regmap, obtains IRQ 0, requests a threaded IRQ, unmasks TMU alarm bits, and saves driver data. The IRQ handler reads `BXTWC_TMUIRQ`, clears matching wake/system alarm bits, and returns handled only for alarm events. Remove masks level-1 and TMU alarm interrupts. Suspend/resume toggles IRQ wake.

## Dependencies
The driver depends on the Broxton Whiskey Cove PMIC MFD parent, regmap, platform IRQ resources, and PM sleep support.

## Integration Points
It binds as a child platform device of the Intel SoC PMIC. Its PM callbacks allow TMU alarm events to wake the system through the platform IRQ line.

## Risks
The handler returns `IRQ_NONE` when the alarm bits are not set, so shared or misrouted interrupts depend on correct PMIC status semantics. Remove masks interrupts with read/write sequences rather than update-bits, so concurrent PMIC users would need compatible access discipline.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_BXTWC_PMIC_TMU`. Runtime signals are successful IRQ request, unmasked TMU alarm bits, handled wake/system alarm interrupts, and working suspend alarm wake.
