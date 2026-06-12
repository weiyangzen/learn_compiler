# Research: sources/linux/drivers/virt/coco/efi_secret/Kconfig

## Purpose
Defines the EFI confidential-computing secret area securityfs driver option.

## Important APIs/Data Structures
`config EFI_SECRET` is a tristate prompt depending on `EFI` and either `X86_64` or `ARM64`. It selects `EFI_COCO_SECRET` and `SECURITYFS`.

## Control Flow
When enabled, Kbuild builds `efi_secret.o`, and the selected symbols ensure EFI CoCo secret-table discovery and securityfs support are available.

## Dependencies
Requires EFI firmware support, a supported architecture, and securityfs.

## Integration Points
This symbol is sourced by the top-level CoCo Kconfig and consumed by the CoCo Makefile. The help text documents the securityfs path `<securityfs>/secrets/coco`.

## Risks
The driver exposes sensitive data to privileged readers via securityfs; correct permissions and deletion/wipe semantics are central to the implementation.

## Test/Build Signals
Config tests should verify symbol visibility on x86_64/arm64 EFI builds and hidden/unmet dependencies elsewhere.
