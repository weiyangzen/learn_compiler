# Research: sources/linux/drivers/net/ipa/Makefile

## Purpose
Kbuild fragment that assembles the Qualcomm IPA driver object list, including core IPA objects, per-version IPA register definitions, per-version GSI register definitions, and per-version IPA data files.

## Important APIs/Data Structures
- Version lists: `IPA_REG_VERSIONS`, `GSI_REG_VERSIONS`, and `IPA_DATA_VERSIONS`.
- Build target: `obj-$(CONFIG_QCOM_IPA) += ipa.o`.
- Object aggregation: `ipa-y` combines core objects, register data under `reg/`, and SoC data under `data/`.

## Control Flow
When `CONFIG_QCOM_IPA` is enabled, Kbuild builds `ipa.o` from every object listed in `ipa-y`. Pattern substitution expands each version list into concrete object paths such as `reg/ipa_reg-v3.1.o`, `reg/gsi_reg-v3.1.o`, and `data/ipa_data-v3.1.o`.

## Dependencies
- Depends on the surrounding Kbuild system and the Kconfig symbol `CONFIG_QCOM_IPA`.
- The listed object files must exist and compile against the same internal IPA headers and version declarations.

## Integration Points
- Pulls `ipa_data-v3.1.o`, the listed source data file in this work item, into the IPA module/built-in driver.
- Connects core implementation files such as main, power, endpoint, GSI, QMI, modem, resource, sysfs, and command logic into one driver artifact.
- Version lists are the integration index for adding or removing IPA/GSI/SoC support.

## Risks
- Adding a new SoC data source without updating `IPA_DATA_VERSIONS` leaves it unbuilt; adding a version without a matching file breaks the build.
- IPA and GSI register version lists differ intentionally, so assuming one-to-one version coverage would be wrong.
- Object ordering can matter for built-in initialization and duplicate symbol detection.

## Test/Build Signals
- Build with `CONFIG_QCOM_IPA=y` and `CONFIG_QCOM_IPA=m`.
- Signals include successful expansion of every versioned object, no missing object paths, and no duplicate or unresolved symbols when linking `ipa.o`.
