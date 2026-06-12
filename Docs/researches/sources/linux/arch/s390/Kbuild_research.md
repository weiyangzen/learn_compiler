# Research: sources/linux/arch/s390/Kbuild

## Purpose
This Kbuild file declares the top-level s390 architecture subdirectories that participate in the kernel build and identifies boot/tools as cleanable subdirectories.

## Important APIs/Data Structures
The key build variables are `obj-y`, `obj-$(CONFIG_...)`, and `subdir-`. It conditionally includes `kvm/`, `hypfs/`, `appldata/`, `pci/`, and `purgatory/`.

## Control Flow
The file is declarative: unconditional s390 subsystems like `kernel/`, `mm/`, `crypto/`, and `net/` are always built, while optional pieces depend on Kconfig selections such as `CONFIG_KVM`, `CONFIG_S390_HYPFS`, `CONFIG_APPLDATA_BASE`, `CONFIG_PCI`, and `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY`.

## Dependencies
It depends on the surrounding Kbuild system and the corresponding Kconfig symbols that select optional directories.

## Integration Points
This is the top-level inclusion point that connects the appldata and purgatory directories from the listed sources into the s390 architecture build.

## Risks
The file itself is low risk, but incorrect conditional wiring would silently omit required architecture subsystems or build unsupported ones.

## Test/Build Signals
Successful directory traversal and object generation for the configured optional subsystems are the direct build signals.
