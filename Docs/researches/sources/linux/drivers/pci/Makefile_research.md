# Research: sources/linux/drivers/pci/Makefile

## Purpose
This Makefile defines object composition for the PCI subsystem. It builds the core PCI implementation when `CONFIG_PCI` is enabled, conditionally adds optional feature files and subdirectories, and propagates debug flags for PCI builds.

## Important APIs and Data Structures
- The main `obj-$(CONFIG_PCI)` line builds core objects including `access.o`, `bus.o`, `probe.o`, `host-bridge.o`, `remove.o`, `pci.o`, `pci-driver.o`, `search.o`, `rebar.o`, `rom.o`, `setup-res.o`, `irq.o`, `vpd.o`, `setup-bus.o`, `vc.o`, `mmap.o`, and `devres.o`.
- PCI subdirectories `msi/`, `pcie/`, and `pwrctrl/` are included under `CONFIG_PCI`.
- Optional feature objects include `ats.o`, `iov.o`, `pci-bridge-emul.o`, `p2pdma.o`, `doe.o`, `tsm.o`, `npem.o`, `tph.o`, and others.
- `subdir-ccflags-$(CONFIG_PCI_DEBUG) := -DDEBUG` enables debug compilation across subordinate PCI code.

## Control Flow
Kbuild evaluates config symbols and appends matching objects or directories to the build. Some entries are inside an `ifdef CONFIG_PCI` block for procfs/sysfs/ACPI/iomap support. Controller and switch directories are included unconditionally through `obj-y`, allowing their own Makefiles and Kconfig-gated object lines to decide what is built.

## Dependencies
Dependencies are entirely Kconfig-driven, especially symbols from `drivers/pci/Kconfig`. The file also relies on normal Kbuild ordering; endpoint library objects are intentionally listed before endpoint users.

## Integration Points
This Makefile is the concrete build companion to `drivers/pci/Kconfig`. It ensures `access.c`, `bus.c`, and `ats.c` are compiled under the appropriate config symbols and routes host controller builds into `drivers/pci/controller/Makefile`.

## Risks
Object ordering can matter for initialization, especially endpoint library ordering and built-in subsystem ordering. A mismatch between Kconfig symbols and object names causes missing symbols or dead config options. Unconditional subdirectory traversal must not accidentally build code without proper local gating.

## Test and Build Signals
Build validation should compare `.config` feature selections against compiled objects, run incremental builds for `CONFIG_PCI=n/y`, `CONFIG_PROC_FS`, `CONFIG_SYSFS`, `CONFIG_ACPI`, `CONFIG_PCI_ATS`, `CONFIG_PCI_IOV`, and `CONFIG_PCI_DEBUG`, and ensure no optional object is built when its symbol is disabled.
