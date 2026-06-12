# Research: sources/linux/drivers/input/misc/cpcap-pwrbutton.c

## Purpose
This file implements the Motorola CPCAP PMIC power-button input driver. It reads the CPCAP sense state for the assigned IRQ and reports `KEY_POWER`, while marking the platform device wake-capable.

## Important APIs and Data Structures
`struct cpcap_power_button` stores the parent regmap, input device, and device pointer. `powerbutton_irq()` is the threaded IRQ handler; `cpcap_power_button_probe()` sets up resources.

The constants identify the CPCAP ON IRQ bit, although the handler uses `cpcap_sense_virq()` rather than direct bit manipulation.

## Control Flow
Probe retrieves the platform IRQ, allocates state and input device, obtains the parent regmap, sets input name/phys and `KEY_POWER` capability, requests a threaded IRQ, registers the input device, and enables wakeup.

The IRQ handler calls `cpcap_sense_virq()` to get the current button state. On success it sends a PM wakeup event, reports the key state, and syncs.

## Dependencies
The driver depends on platform devices, Motorola CPCAP MFD helpers, regmap, threaded IRQs, OF matching, PM wakeup, and input core.

## Integration Points
It matches `motorola,cpcap-pwrbutton` and platform alias `cpcap-pwrbutton` under a CPCAP MFD parent that supplies a regmap. Userspace receives the `cpcap-pwrbutton` input device.

## Risks
Probe fails if the parent regmap is absent. The handler logs read failures but treats the IRQ as handled. Wakeup behavior depends on platform power-management configuration in addition to `device_init_wakeup()`.

## Test and Build Signals
Build requires CPCAP MFD definitions. Runtime tests should verify IRQ acquisition, parent regmap lookup, `cpcap_sense_virq()` state-to-key mapping, PM wakeup events on button IRQs, OF matching, and input registration failure cleanup.
