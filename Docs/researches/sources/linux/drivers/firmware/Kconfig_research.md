# Research: sources/linux/drivers/firmware/Kconfig

## Purpose

This Kconfig file defines the top-level `Firmware Drivers` menu and selects the build-time options for platform firmware interfaces. It also includes subordinate firmware driver Kconfig files for Arm SCMI, Arm FF-A, EFI, PSCI, vendor firmware, and other platform-specific firmware providers.

## Important APIs/Data Structures

- Top-level menu entries include `ARM_SCPI_PROTOCOL`, `ARM_SDE_INTERFACE`, `EDD`, `FIRMWARE_MEMMAP`, `DMIID`, `DMI_SYSFS`, `ISCSI_IBFT`, `RASPBERRYPI_FIRMWARE`, `FW_CFG_SYSFS`, `INTEL_STRATIX10_SERVICE`, `MTK_ADSP_IPC`, `SYSFB`, `TH1520_AON_PROTOCOL`, `TI_SCI_PROTOCOL`, `TRUSTED_FOUNDATIONS`, and `TURRIS_MOX_RWTM`.
- Dependency expressions gate options by architecture, firmware tables, mailbox support, SCSI, sysfs, debug facilities, and SoC families.
- `source` statements compose the firmware menu from subdirectories such as `arm_scmi`, `arm_ffa`, `efi`, `psci`, `qcom`, `tegra`, and `xilinx`.

## Control Flow

- Kconfig presents `menu "Firmware Drivers"` and first sources Arm SCMI options.
- It then declares a series of standalone firmware driver options and feature flags with their dependencies and help text.
- The Turris MOX RWTM option opens a conditional sub-menu for key-control signing support.
- Near the end it sources additional firmware-provider Kconfig files, then closes the firmware menu.

## Dependencies

- Depends on the kernel Kconfig language and build system.
- Individual configs depend on architecture symbols (`ARM`, `ARM64`, `X86`, `RISCV`, etc.), infrastructure symbols (`MAILBOX`, `SYSFS`, `ACPI`, `SCSI`), and vendor/platform symbols.
- Several options select helper features such as `SYSFB`, `BOOT_VESA_SUPPORT`, `ISCSI_BOOT_SYSFS`, or hardware support used by the selected firmware driver.

## Integration Points

- Controls which firmware driver objects are eligible for compilation in `drivers/firmware/Makefile` and subdirectory Makefiles.
- Provides user-visible configuration help for firmware interfaces that client drivers consume later.
- The `source` ordering integrates the Arm SCMI and Arm FF-A submenus into the same top-level firmware driver menu.

## Risks

- Incorrect dependencies can expose drivers on unsupported platforms or hide them from valid builds.
- `select` statements can force lower-level features on and must remain compatible with their own dependencies.
- Moving or renaming sourced Kconfig files requires corresponding build-system updates.
- Some options are early-boot or platform-critical; changing defaults such as `DMIID`, `SYSFB_SIMPLEFB`, or architecture defaults can alter boot behavior.

## Test/Build Signals

- Build signal: `make *config` should parse the file and all sourced firmware Kconfig files without warnings.
- Configuration signal: selected symbols should cause matching objects or subdirectories in `drivers/firmware/Makefile` to build.
- Regression signal: dependency mistakes surface as unmet direct-dependency warnings, missing menu entries, or link errors for objects gated differently than their configs.
