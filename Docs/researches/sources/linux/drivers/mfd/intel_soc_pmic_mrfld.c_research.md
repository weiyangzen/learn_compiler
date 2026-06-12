# Research: sources/linux/drivers/mfd/intel_soc_pmic_mrfld.c

## Purpose
This platform MFD driver supports the Intel Merrifield Basin Cove PMIC through SCU IPC. It exposes a custom regmap and registers child devices with level-2 IRQs supplied directly by firmware/IOAPIC resources.

## Important APIs/Data Structures
`irq_level2_resources` holds seven IRQ resources filled at probe time. `bcove_dev` maps those IRQs to child drivers including power button, TMU, thermal, BCU, ADC, charger/power source, GPIO, and region. `bcove_regmap_config` uses SCU IPC byte read/write callbacks.

## Control Flow
Probe allocates `struct intel_soc_pmic`, obtains the SCU IPC device, initializes a regmap backed by `intel_scu_ipc_dev_ioread8()` and `iowrite8()`, fills each level-2 IRQ resource from platform IRQ indices, and registers all child devices.

## Dependencies
It depends on ACPI platform enumeration, Intel SCU IPC, regmap custom callbacks, MFD core, and Basin Cove register definitions.

## Integration Points
The driver matches ACPI ID `INTC100E`. Unlike other PMIC drivers in this group, it does not create a regmap IRQ chip because firmware services level-1 IRQs.

## Risks
Every platform IRQ index must be present and in the expected order. `devm_intel_scu_ipc_dev_get()` returning NULL is treated as `-ENOMEM`, so probe deferral semantics differ from some other SCU users.

## Test/Build Signals
Runtime signals include SCU IPC availability, seven IRQ resources filled, and all Basin Cove child platform devices registered.
