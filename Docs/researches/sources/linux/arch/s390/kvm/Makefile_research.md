# Research: sources/linux/arch/s390/kvm/Makefile

## Purpose
- Defines the s390 KVM object composition and include paths for building the architecture’s virtualization host implementation.

## Important APIs and Data Structures
- Includes `virt/kvm/Makefile.kvm` for shared KVM build logic.
- `ccflags-y := -Ivirt/kvm -Iarch/s390/kvm` sets include visibility for KVM-private headers.
- `kvm-y` enumerates the constituent implementation objects such as `kvm-s390.o`, `intercept.o`, `interrupt.o`, `vsie.o`, `pv.o`, `gmap.o`, and `faultin.o`.
- `kvm-$(CONFIG_VFIO_PCI_ZDEV_KVM) += pci.o` conditionally adds PCI passthrough support.

## Control Flow
- Kbuild collects the listed objects into `kvm.o` when `CONFIG_KVM` is enabled, with optional `pci.o` depending on the VFIO zdev symbol.

## Dependencies
- Depends on the selected `CONFIG_KVM`/`CONFIG_VFIO_PCI_ZDEV_KVM` symbols and generic KVM make infrastructure.

## Integration Points
- Directly controlled by the Kconfig symbols in `arch/s390/kvm/Kconfig`.
- Produces the s390 KVM host module or built-in object linked into the kernel.

## Risks
- Object-list drift can omit required virtualization functionality or create unresolved symbol/link errors.
- Include-path changes affect all s390 KVM source files and may hide accidental header dependencies.

## Test/Build Signals
- Successful assembly of `kvm.o` and optional `pci.o` during `CONFIG_KVM` builds is the main signal.
- Runtime validation comes from a functional `/dev/kvm` on s390 hosts.
