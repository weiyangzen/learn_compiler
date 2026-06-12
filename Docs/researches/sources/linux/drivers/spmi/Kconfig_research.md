# Research: sources/linux/drivers/spmi/Kconfig

## Purpose
This file defines the configuration menu for the Linux SPMI framework and several SPMI controller drivers. It gates the core framework and platform-specific controller options for Apple, Hisilicon, Qualcomm PMIC arbiter, and MediaTek PMIF controllers.

## Important APIs/data structures
The relevant Kconfig symbols are `SPMI`, `SPMI_APPLE`, `SPMI_HISI3670`, `SPMI_MSM_PMIC_ARB`, and `SPMI_MTK_PMIF`. `SPMI` is a tristate menuconfig and all driver symbols are nested under `if SPMI`, so the controller options are only visible when the framework is enabled.

## Control flow
Selecting `SPMI` enables the SPMI support menu and allows subordinate controller drivers to be selected as built-in or module-compatible tristate entries. Each controller option adds platform dependencies: Apple depends on `ARCH_APPLE || COMPILE_TEST`; Hisilicon depends on `ARM64 || COMPILE_TEST` and `HAS_IOMEM`; Qualcomm depends on `ARCH_QCOM || COMPILE_TEST`, `HAS_IOMEM`, defaults to `ARCH_QCOM`, and selects hierarchical IRQ domains; MediaTek depends on `ARCH_MEDIATEK || COMPILE_TEST`.

## Dependencies
This file depends on architecture symbols, `COMPILE_TEST`, `HAS_IOMEM`, and `IRQ_DOMAIN_HIERARCHY`. It does not define code itself, but it controls whether the objects in the SPMI Makefile are compiled and whether required IRQ-domain support is selected for controllers that need it.

## Integration points
The Makefile consumes these symbols to build `spmi.o`, `spmi-devres.o`, and controller object files. Platform device drivers in the listed source files are reachable only when their corresponding symbols are enabled. The help text explains that SPMI is a two-wire interface between processors and PMIC devices, and the Qualcomm/MediaTek entries explicitly state they are required to communicate with their PMICs and SPMI devices.

## Risks
Missing `HAS_IOMEM` or architecture dependencies can hide drivers from normal builds even if a device tree contains matching nodes. `COMPILE_TEST` broadens build coverage but does not prove runtime platform support. `SPMI_MTK_PMIF` does not select `IRQ_DOMAIN_HIERARCHY` here even though the MTK source uses IRQ domains for SPMI v2 interrupt handling, so build coverage depends on the rest of the kernel configuration satisfying those APIs.

## Test/build signals
Configuration tests should verify `SPMI=y/m` builds the framework and devres helpers, each controller symbol pulls in only its expected object, `SPMI_MSM_PMIC_ARB` defaults on Qualcomm builds, Hisilicon and Qualcomm select hierarchical IRQ-domain support, and all controller entries remain buildable under `COMPILE_TEST` with required architecture/I/O prerequisites.
