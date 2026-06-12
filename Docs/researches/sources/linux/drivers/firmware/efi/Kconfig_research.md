# Research: sources/linux/drivers/firmware/efi/Kconfig

## Purpose
This Kconfig file defines the user-visible and internal configuration switches for EFI subsystem features: runtime variable pstore, soft-reserved memory, DXE memory attributes, generic stub/zboot, ARM DTB loading, bootloader control, capsule loading, runtime service testing, Apple properties, reset-attack mitigation, RCI2 table export, early PCI DMA disabling, and EFI early console.

## Important APIs/Data Structures
The important "data structures" are Kconfig symbols and their dependency/select graph. `EFI_VARS_PSTORE`, `EFI_SOFT_RESERVE`, `EFI_DXE_MEM_ATTRIBUTES`, `EFI_ZBOOT`, `EFI_ARMSTUB_DTB_LOADER`, `EFI_BOOTLOADER_CONTROL`, `EFI_CAPSULE_LOADER`, `EFI_TEST`, `EFI_DEV_PATH_PARSER`, `APPLE_PROPERTIES`, `RESET_ATTACK_MITIGATION`, `EFI_RCI2_TABLE`, `EFI_DISABLE_PCI_DMA`, and `EFI_EARLYCON` gate the corresponding objects and behavior in Makefiles and C files.

## Control Flow
Configuration starts under the `EFI` menu and only appears when top-level `EFI` is enabled. Boolean and tristate options then constrain which drivers are built, whether module choices exist, and which helper libraries are selected. Several symbols are internal plumbing selected by architecture Kconfig, such as `EFI_PARAMS_FROM_FDT`, `EFI_RUNTIME_WRAPPERS`, and `EFI_GENERIC_STUB`.

## Dependencies
Dependencies include architecture symbols such as `X86`, `ARM`, `RISCV`, and `LOONGARCH`, subsystem symbols such as `PSTORE`, `ACPI_HMAT`, `EFI_STUB`, `UCS2_STRING`, and compression support symbols for zboot.

## Integration Points
The options feed `drivers/firmware/efi/Makefile`, `libstub/Makefile`, command-line behavior, exported sysfs surfaces, capsule userspace device creation, and arch EFI boot paths. User-facing help text documents operational caveats for risky options such as capsule loading and early PCI DMA clearing.

## Risks
Misconfigured dependencies can silently remove runtime services, firmware-update support, or sysfs surfaces. Tristate options that depend on runtime services may build successfully but return `-ENODEV` at runtime if firmware lacks support. Security-related options require userspace policy coordination.

## Test/Build Signals
Build signals are object inclusion in the EFI Makefiles and successful allmodconfig/allyesconfig coverage for each architecture. Runtime signals include pstore registration, `/dev/efi_capsule_loader`, `/sys/firmware/efi`, Apple property assignment, and zboot image creation when selected.
