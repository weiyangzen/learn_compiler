# Research: sources/linux/drivers/platform/x86/intel/mrfld_pwrbtn.c

## Purpose
This driver exposes the Merrifield Basin Cove PMIC power button as a Linux input key and enables it as a wake source.

## Important APIs/Data Structures
Register `BCOVE_PBSTATUS` and bit `BCOVE_PBSTATUS_PBLVL` encode press versus release. The driver also unmasks Basin Cove power-button interrupt bits in `BCOVE_MIRQLVL1` and `BCOVE_MPBIRQ`. It registers an input device with `KEY_POWER`.

## Control Flow
Probe obtains IRQ 0, allocates/registers the input device, stores the parent regmap, requests a shared threaded IRQ, unmasks PMIC power-button interrupts, and configures wakeirq. The IRQ handler reads button status, reports key state, syncs input, and unmasks level-1 power-button interrupt again. Remove clears wake settings.

## Dependencies
The file depends on the Merrifield Intel SoC PMIC MFD/regmap definitions, input core, platform IRQ resources, PM wakeirq helpers, and threaded IRQ support.

## Integration Points
It binds platform ID `mrfld_bcove_pwrbtn`. Userspace receives standard power-button input events, and suspend/resume can use the PMIC IRQ for wake.

## Risks
Regmap read failures return `IRQ_NONE`, which could lead to repeated interrupts if hardware remains asserted. IRQ is requested shared, so status checking is important. Correct unmasking depends on Basin Cove register definitions from the MFD header.

## Test/Build Signals
Build is controlled by `CONFIG_INTEL_MRFLD_PWRBTN`. Runtime signals include input event generation, no stuck PMIC IRQ after button presses, and wake from suspend through the configured IRQ.
