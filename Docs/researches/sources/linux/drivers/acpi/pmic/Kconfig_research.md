# Research: sources/linux/drivers/acpi/pmic/Kconfig

## Purpose
Declares the Kconfig surface for ACPI PMIC operation-region support, covering the shared Intel PMIC opregion core and multiple platform-specific PMIC implementations.

## Important APIs/Data Structures
The key data here are config symbols rather than runtime structs: `PMIC_OPREGION` gates the shared Intel PMIC framework, while per-platform booleans such as `BYTCRC_PMIC_OPREGION`, `CHTCRC_PMIC_OPREGION`, `XPOWER_PMIC_OPREGION`, `BXT_WC_PMIC_OPREGION`, `CHT_WC_PMIC_OPREGION`, `CHT_DC_TI_PMIC_OPREGION`, and `TPS68470_PMIC_OPREGION` select concrete drivers.

## Control Flow
There is no runtime control flow, but the file establishes build-time enablement rules. `PMIC_OPREGION` opens a submenu for the Intel-family opregion drivers, and each option adds dependency constraints on the matching MFD or platform support symbol so opregion code is only built when the underlying PMIC core exists.

## Dependencies
Dependencies are explicit Kconfig relationships to `INTEL_SOC_PMIC`, `INTEL_SOC_PMIC_BXTWC`, `INTEL_SOC_PMIC_CHTWC`, `INTEL_SOC_PMIC_CHTDC_TI`, `MFD_AXP20X_I2C`, `IOSF_MBI=y`, and `INTEL_SKL_INT3472`.

## Integration Points
Directly drives the object selection in `drivers/acpi/pmic/Makefile` and therefore which operation-region handlers get linked into the kernel. The help text also documents that these are bool options because the ACPI opregions must exist before dependent devices probe.

## Risks
Incorrect dependency modeling would surface as link failures or devices probing before their opregion handlers exist. Because most options are `bool`, there is no module-load fallback for late registration.

## Test/Build Signals
Primary signals are Kconfig visibility and whether the corresponding object files appear in the build. Enabling a symbol should lead to the matching builtin platform driver being present at boot.
