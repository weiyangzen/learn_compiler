# Research: sources/linux/include/soc/qcom/qcom-spmi-pmic.h

## Purpose
This header defines Qualcomm SPMI PMIC subtype and fabrication identifiers and exposes a helper to retrieve parsed PMIC identity information for a device.

## Important APIs/Data Structures
The file contains many subtype constants such as `COMMON_SUBTYPE`, `PM8941_SUBTYPE`, `PM8998_SUBTYPE`, `PM8150_SUBTYPE`, `PMK8350_SUBTYPE`, `PMM8650AU_SUBTYPE`, and `PMM8650AU_PSAIL_SUBTYPE`. It also defines fabrication IDs for selected PMICs, including `PMI8998_FAB_ID_*` and `PM660_FAB_ID_*`. `struct qcom_spmi_pmic` stores `type`, `subtype`, `major`, `minor`, `rev2`, `fab_id`, and `name`. `qcom_pmic_get()` returns a const pointer to this descriptor.

## Control Flow
Consumer drivers call `qcom_pmic_get(dev)` to inspect PMIC identity and branch on subtype, revision, fab ID, or name when applying quirks or feature support.

## Dependencies
It includes `<linux/device.h>` for `struct device`. The rest is self-contained constants and a data structure.

## Integration Points
It integrates with Qualcomm SPMI PMIC core and child drivers that need PMIC-specific behavior, such as regulators, power keys, chargers, GPIOs, and thermal/ADC blocks.

## Risks
Subtype constants must match hardware documentation and SPMI-reported values. New PMIC variants require adding constants and backing lookup support elsewhere. Callers must handle `qcom_pmic_get()` failures or unsupported PMIC identities.

## Test/Build Signals
Build signals are PMIC consumers compiling against the struct and constants. Runtime signals include correct PMIC identification, expected subtype/revision/fab values in quirks, and successful probe of PMIC child devices.
