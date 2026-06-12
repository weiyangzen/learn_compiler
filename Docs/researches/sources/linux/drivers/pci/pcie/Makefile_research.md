# Research: sources/linux/drivers/pci/pcie/Makefile

## Purpose

The PCIe `Makefile` maps Kconfig feature symbols to object files for PCI Express port services and related functionality. It is the build wiring that decides which service implementations become part of the kernel or modules.

## Important APIs/Data Structures

No C APIs or data structures are defined here. The important build targets are `pcieportdrv-y`, which combines `portdrv.o` with `rcec.o`, and the `obj-*` assignments that add service objects based on configuration symbols.

## Control Flow

The build flow is declarative. If `CONFIG_PCIEPORTBUS` is enabled, `pcieportdrv.o` and `bwctrl.o` are built. `aspm.o` is always included through `obj-y`, allowing LTR/L1SS helpers to exist even when full ASPM policy control is conditionally compiled inside the C file. AER, CXL RCH AER handling, AER injection, PME, DPC, PTM, and EDR are included only when their corresponding symbols are selected.

## Dependencies

The file depends on Kbuild conventions and the Kconfig symbols defined in `Kconfig` and elsewhere. The object list also shows compile-time coupling: `aer.o` is paired with `err.o` and `tlp.o` under `CONFIG_PCIEAER`; CXL RCH AER handling is keyed by `CONFIG_CXL_RAS`; `portdrv.o` is linked with RCEC support through `pcieportdrv-y`.

## Integration Points

The `Makefile` integrates all listed PCIe service source files into the kernel build. `portdrv.o` is the service bus host; `aer.o`, `pme.o`, `dpc.o`, and `bwctrl.o` register service drivers with it; `edr.o` integrates ACPI firmware-assisted DPC recovery; `ptm.o` provides PCIe PTM helpers; and `aspm.o` provides ASPM/LTR support used by PCI core enumeration and runtime paths.

## Risks

Risks are mostly build-graph mismatches. If an object is built without the declarations or stubs it expects, configurations can fail. If a helper is moved behind a config guard while callers remain unconditional, link failures or dead stubs can appear. The unconditional `aspm.o` build is intentional because some save/restore helpers are needed regardless of full ASPM support; changing that would affect PCI PM paths.

## Test/Build Signals

Useful build signals are successful compilation with `PCIEPORTBUS` on and off, `PCIEAER` on and off, modular `PCIEAER_INJECT`, and enabled DPC/EDR/PTM combinations. The object list should match service registration: `pcie_portdrv_init()` should be present when `PCIEPORTBUS=y`, AER recovery symbols should exist when `PCIEAER=y`, and no unresolved references should appear when features are disabled.
