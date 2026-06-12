# Research: sources/linux/drivers/mailbox/Kconfig

## Purpose
`drivers/mailbox/Kconfig` defines the configuration menu for the Linux mailbox subsystem and its controller/test drivers. It is the build-time selection layer that determines which mailbox controller sources can be compiled.

## Important APIs/Data Structures
The top-level symbol is `MAILBOX`, a `menuconfig` boolean enabling the subsystem menu. Relevant symbols for this work item are `ARM_MHU`, `ARM_MHU_V2`, and the rest of the controller options that map to Makefile objects. Each entry specifies type (`bool` or `tristate`), dependencies, defaults, and help text.

## Control Flow
Kconfig has declarative flow: if `MAILBOX` is enabled, controller options become visible subject to their dependencies. `ARM_MHU` and `ARM_MHU_V2` both depend on `ARM_AMBA`; `ARM_MHU_V3` is separate and depends on ARM64/OF/IOMEM conditions.

## Dependencies
Dependencies include architecture symbols (`ARM_AMBA`, `ARM64`, `ARCH_*`), common capabilities (`OF`, `HAS_IOMEM`, `ACPI`, `RISCV_SBI`), and feature selections such as `GENERIC_MSI_IRQ` for Broadcom FlexRM.

## Integration Points
The selected Kconfig symbols are consumed by `drivers/mailbox/Makefile` to include controller object files. Mailbox client drivers elsewhere depend on `MAILBOX` and request channels from controllers enabled here.

## Risks
The subset shows `config BCM_FLEXRM_MBOX` declaring `tristate "Broadcom FlexRM Mailbox"` twice, which is likely a Kconfig syntax/build issue. Dependency accuracy matters: missing `OF`/`HAS_IOMEM` constraints can expose drivers to invalid builds, while overly strict architecture gates reduce compile-test coverage.

## Test/Build Signals
Run Kconfig parsing through normal kernel configuration generation. Build signals include `CONFIG_ARM_MHU=m/y` producing `arm_mhu.o` and `arm_mhu_db.o`, `CONFIG_ARM_MHU_V2=m/y` producing `arm_mhuv2.o`, and menu visibility matching dependency expectations.
