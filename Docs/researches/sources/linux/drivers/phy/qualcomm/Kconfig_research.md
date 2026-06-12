# Research: sources/linux/drivers/phy/qualcomm/Kconfig

## Purpose
This file defines Kconfig symbols for Qualcomm and Atheros PHY drivers. It controls which PHY drivers can be built, their architecture and subsystem dependencies, and whether they select the generic PHY framework or related helper subsystems.

## Important APIs/Data Structures
- `config PHY_ATH79_USB`, `PHY_QCOM_APQ8064_SATA`, `PHY_QCOM_EDP`, `PHY_QCOM_IPQ4019_USB`, `PHY_QCOM_IPQ806X_SATA`, `PHY_QCOM_EUSB2_REPEATER`, and `PHY_QCOM_IPQ806X_USB` are the symbols covering source files in this work item.
- `menuconfig PHY_QCOM_QMP` groups QMP subdrivers.
- `select GENERIC_PHY` appears on most generic PHY drivers, while some entries also select or depend on `MFD_SYSCON`, `COMMON_CLK`, `TYPEC`, `DRM`, `NVMEM`, `USB_ULPI_BUS`, or `EXTCON`.

## Control Flow
Kconfig has declarative control flow: symbols become visible when dependency expressions are satisfied, defaults can enable them based on other options, and selected dependencies are forced when a symbol is enabled. The `if PHY_QCOM_QMP` block scopes QMP subdriver options under the parent menuconfig.

## Dependencies
Dependencies tie PHY drivers to OF, Qualcomm architecture or compile-test builds, common clock support, USB, PCI, DRM, Type-C, NVMEM, and memory-mapped I/O availability. These dependencies are build-time constraints rather than runtime code paths.

## Integration Points
The Makefile maps these symbols to object files. Driver source files rely on the symbols here to pull in generic PHY support and prevent invalid build combinations, such as extcon built as a module while a dependent PHY is built in.

## Risks
Incorrect dependencies can create unmet symbol references or hide drivers from valid compile-test configurations. Broad `select GENERIC_PHY` use is necessary for the listed drivers but can mask missing direct dependencies if source code gains new subsystem calls.

## Test/Build Signals
Signals include `make oldconfig` visibility, `COMPILE_TEST` coverage for non-Qualcomm builds, and successful builds of selected objects through the corresponding Makefile entries.
