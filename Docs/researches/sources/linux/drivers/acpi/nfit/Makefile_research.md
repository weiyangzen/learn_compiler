# Research: sources/linux/drivers/acpi/nfit/Makefile

## Purpose
This Makefile defines how the ACPI NFIT driver is assembled once `CONFIG_ACPI_NFIT` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_ACPI_NFIT) := nfit.o` is the top-level build rule that produces the NFIT module or built-in object.
- `nfit-y := core.o` and `nfit-y += intel.o` declare the always-linked implementation objects.
- `nfit-$(CONFIG_X86_MCE) += mce.o` conditionally adds machine-check support when x86 MCE is enabled.
- The file is pure build metadata; it does not declare runtime C APIs.

## Control Flow
- If `CONFIG_ACPI_NFIT` is disabled, nothing in this directory is linked.
- If enabled, `nfit.o` is composed from `core.o` and `intel.o`, with `mce.o` appended only when `CONFIG_X86_MCE=y`.
- This layered composition implies a base NFIT implementation plus architecture-specific optional error-handling integration.

## Dependencies
- `CONFIG_ACPI_NFIT` from `nfit/Kconfig`.
- `CONFIG_X86_MCE` for the optional `mce.o` object.
- Kbuild object-composition rules.

## Integration Points
- The object list shows that the NFIT driver is split into a core implementation, Intel-specific logic, and optional x86 machine-check hooks.
- Build-time composition here must stay aligned with the symbols and help text in `Kconfig`.

## Risks
- A mismatch between config expectations and object composition would surface as link failures or missing runtime features.
- The conditional `mce.o` inclusion means behavior can differ materially between x86 kernels with and without MCE support, even when `ACPI_NFIT` is enabled in both.

## Test/Build Signals
- The primary build signal is the generated `nfit.o` link composition under the active `.config`.
- Presence or absence of `mce.o` in the final object list is the key variant-specific signal exposed by this file.
