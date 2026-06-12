# Research: sources/linux/drivers/misc/ocxl/Kconfig

## Purpose
This Kconfig fragment declares OpenCAPI/OCXL support options. It enables userspace access to coherent OpenCAPI accelerators through `/dev/ocxl/` devices on supported PowerNV PCI hotplug systems.

## Important APIs/data structures
`OCXL_BASE` is a boolean helper selecting `PPC_COPRO_BASE`. `OCXL` is the user-visible tristate `"OpenCAPI coherent accelerator support"`, depends on `HOTPLUG_PCI_POWERNV`, selects `OCXL_BASE`, and defaults to module.

## Control flow
There is no runtime flow. Configuration selection determines whether the OCXL object set in the Makefile is built as a module, built in, or omitted. Dependency selection also ensures the required PowerPC copro infrastructure is enabled.

## Dependencies
The key dependency is `HOTPLUG_PCI_POWERNV`, reflecting that this driver targets PowerNV OpenCAPI links rather than generic PCI CXL. `PPC_COPRO_BASE` is selected through `OCXL_BASE`.

## Integration points
The `OCXL` symbol is consumed by `drivers/misc/ocxl/Makefile`. Enabling it builds the multi-object `ocxl` driver that registers `/dev/ocxl/` accelerator devices.

## Risks
The option is platform-specific. Enabling it outside matching PowerNV/OpenCAPI hardware is only useful for build coverage, and runtime support depends on architecture firmware and NPU/OpenCAPI link helpers not defined in this subset.

## Test/build signals
Build signal is successful `CONFIG_OCXL=m` or `=y` compilation with PowerNV PCI hotplug support. Runtime signal is OCXL PCI function discovery and creation of `/dev/ocxl/` device nodes for AFUs.
