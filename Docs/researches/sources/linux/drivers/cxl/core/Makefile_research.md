# Research: sources/linux/drivers/cxl/core/Makefile

## Purpose
Defines the internal composition of the CXL core object and the conditional inclusion of optional core features.

## Important APIs/data structures
- `obj-$(CONFIG_CXL_BUS) += cxl_core.o`
- `obj-$(CONFIG_CXL_SUSPEND) += suspend.o`
- `cxl_core-y` list including `port.o`, `pmem.o`, `regs.o`, `memdev.o`, `mbox.o`, `pci.o`, `hdm.o`, `pmu.o`, and `cdat.o`
- Conditional additions for tracing, region support, MCE, features, EDAC, RAS, and ATL.

## Control flow
This Makefile governs link composition rather than runtime control flow. Its `cxl_core-y` list defines the baseline core subsystem, while feature-specific `cxl_core-$(CONFIG_...)` fragments pull in optional region management, error handling, CDAT parsing, and PRM address translation. `atl.o` only appears when `CONFIG_CXL_ATL` is enabled, and `cdat.o` is part of the always-built core list in this subset.

## Dependencies
- Controlled by the main CXL Kconfig symbols.
- Includes `ccflags-y` to pull headers from `drivers/cxl`.

## Integration points
- Shows how `cdat.c`, `atl.c`, and `core.h` sit inside the wider `cxl_core` object.
- Establishes the conditional nature of PRM address translation and suspend support.

## Risks
- Link composition changes subsystem surface area materially; for example, `atl.o` disappears entirely without `CONFIG_CXL_ATL`.
- Because `cxl_core.o` aggregates many units, inter-file symbol mismatches fail at link time across a broad surface.

## Test/build signals
- Primary signal is successful creation of `cxl_core.o` under the chosen config set.
- No runtime behavior is defined here directly.
