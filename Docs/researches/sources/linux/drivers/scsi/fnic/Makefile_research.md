# Research: sources/linux/drivers/scsi/fnic/Makefile

## Purpose

This Makefile defines the Cisco fnic FCoE SCSI driver build composition. It builds `fnic.o` when `CONFIG_FCOE_FNIC` is enabled and lists the object files linked into that composite driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_FCOE_FNIC) += fnic.o` connects Kconfig selection to the composite module/object.
- `fnic-y := ...` lists implementation objects: FIP, attributes, ISR, main PCI/device logic, resources, FCS/FDLS discovery, SCSI command handling, tracing, debugfs, vNIC queue/device/interrupt/resource helpers, and PCI subsystem device IDs.

## Control Flow

There is no runtime control flow in the Makefile. At build time, kbuild expands `fnic-y` into the list of compilation units that are linked into `fnic.o` when the fnic driver is selected.

## Dependencies

The file depends on Linux kbuild semantics for composite objects and the `CONFIG_FCOE_FNIC` configuration symbol. The listed object names imply dependencies on the corresponding source files in the same directory, but this report is scoped to the Makefile itself.

## Integration Points

- Integrates fnic into the kernel SCSI driver build.
- Groups FCoE/FIP, SCSI, discovery, vNIC, tracing, and debugfs implementation pieces into one driver artifact.
- The object list determines which internal modules provide symbols to each other during link.

## Risks

- Missing an object from `fnic-y` would produce unresolved symbols or silently remove functionality from the fnic driver.
- Reordering usually does not matter for kbuild linking, but duplicate or misspelled object entries would break builds.
- The Makefile only builds when `CONFIG_FCOE_FNIC` is enabled; configuration coverage is required to catch compile errors in these sources.

## Test/Build Signals

- Primary signal is a kernel build with `CONFIG_FCOE_FNIC=y` or `m` producing `fnic.o`/`fnic.ko`.
- Link errors would indicate missing or stale entries in `fnic-y`.
- A build with `CONFIG_FCOE_FNIC` unset should omit the fnic driver entirely.
