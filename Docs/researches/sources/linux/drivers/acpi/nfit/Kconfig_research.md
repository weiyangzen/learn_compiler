# Research: sources/linux/drivers/acpi/nfit/Kconfig

## Purpose
This Kconfig file declares the build-time options for the ACPI NFIT driver, which probes the ACPI NVDIMM Firmware Interface Table and connects discovered resources to the libnvdimm subsystem.

## Important APIs/Data Structures
- `config ACPI_NFIT` is the main tristate option for building the driver as built-in or module (`nfit`).
- `config NFIT_SECURITY_DEBUG` is a subordinate boolean that controls whether debug output can include sensitive NVDIMM security-command payloads.
- The file itself defines configuration symbols rather than runtime APIs or C data structures.

## Control Flow
- Enabling `ACPI_NFIT` pulls in the driver build and selects `LIBNVDIMM`.
- The option is gated by `PHYS_ADDR_T_64BIT`, `BLK_DEV`, and `ARCH_HAS_PMEM_API`, which together encode the expected architectural and storage prerequisites.
- If `NFIT_SECURITY_DEBUG` is enabled, downstream code can conditionally expose deeper debug logging for security commands.

## Dependencies
- Kconfig symbols: `PHYS_ADDR_T_64BIT`, `BLK_DEV`, `ARCH_HAS_PMEM_API`, and `LIBNVDIMM`.
- The corresponding object composition is defined separately in `nfit/Makefile`.

## Integration Points
- This file determines whether the NFIT code enters the kernel build at all.
- The `select LIBNVDIMM` relationship ties ACPI table discovery directly to the generic persistent-memory stack.
- The security-debug option is an integration point between policy and whatever NFIT command/logging code consumes that symbol.

## Risks
- `NFIT_SECURITY_DEBUG` is explicitly sensitive because enabling it can expose clear-text security material in logs during development.
- The dependency chain prevents misbuilds on unsupported architectures, but it also means NFIT can disappear from configs unexpectedly if one prerequisite changes.

## Test/Build Signals
- The clearest build signal is whether `CONFIG_ACPI_NFIT` and optionally `CONFIG_NFIT_SECURITY_DEBUG` are set in the final kernel configuration.
- Help text establishes the intended module name (`nfit`) and documents the functional scope expected when the symbol is enabled.
