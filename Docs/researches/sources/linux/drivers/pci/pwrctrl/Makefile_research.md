# Research: sources/linux/drivers/pci/pwrctrl/Makefile

## Purpose

This Makefile maps PCI power-control Kconfig symbols to kernel objects. It builds the shared pwrctrl core and optional provider modules for generic, power-sequenced, and TC9563 devices.

## Important APIs and Data Structures

- `obj-$(CONFIG_PCI_PWRCTRL)` emits `pci-pwrctrl-core.o`.
- `pci-pwrctrl-core-y := core.o` maps the core aggregate object to `core.c`.
- `obj-$(CONFIG_PCI_PWRCTRL_PWRSEQ)` emits `pci-pwrctrl-pwrseq.o`.
- `obj-$(CONFIG_PCI_PWRCTRL_GENERIC)` emits `pci-pwrctrl-generic.o`, with `generic.c` as its implementation.
- `obj-$(CONFIG_PCI_PWRCTRL_TC9563)` emits `pci-pwrctrl-tc9563.o`.

## Control Flow

There is no runtime control flow. During kbuild evaluation, each `obj-$()` assignment expands to either built-in, module, or empty output based on the selected configuration. Aggregate `-y` lines choose the source objects linked into the named composite object.

## Dependencies

The file depends on symbols declared in `Kconfig` and source files in the same directory. The resulting modules also depend on external subsystems through their C files: platform devices, OF, regulators, clocks, power sequencing, GPIO, and I2C.

## Integration Points

This Makefile is the build bridge between `drivers/pci/pwrctrl/Kconfig` and the PCI pwrctrl implementation files. The generated object names become module names for loadable builds and must match provider driver expectations and module metadata.

## Risks

Object naming must stay consistent with source file names and exported symbols. If a provider selects `PCI_PWRCTRL` but the Makefile does not build the core object, provider modules will fail to link against exported pwrctrl helpers. Composite object definitions are currently simple; adding more sources would require extending the appropriate `*-y` list.

## Test and Build Signals

Build tests should compile configurations with each symbol built-in and as a module. Expected outputs are `pci-pwrctrl-core.o`, `pci-pwrctrl-pwrseq.o`, `pci-pwrctrl-generic.o`, and `pci-pwrctrl-tc9563.o` according to configuration. Link success verifies that provider modules can resolve core exports.
