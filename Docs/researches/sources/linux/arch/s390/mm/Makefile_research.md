# Research: sources/linux/arch/s390/mm/Makefile

## Purpose
This Makefile selects the s390 memory-management objects that are always built and those that depend on optional MM, debug, paging, or KVM configurations.

## Important APIs/Data Structures
The significant build declarations are the unconditional `obj-y` lists for core MM objects and conditional additions for `cmm.o`, `physaddr.o`, `hugetlbpage.o`, `dump_pagetables.o`, `pfault.o`, and `gmap_helpers.o`.

## Control Flow
Control flow is pure Kbuild evaluation. `gmap_helpers.o` is built whenever KVM is enabled, even if configured as a module, via `$(subst m,y,$(CONFIG_KVM))`.

## Dependencies
It depends on the s390 MM source set and the relevant config options controlling cooperative memory management, debug virtual addressing, hugetlb, pagetable dumping, pfault, and KVM/GMAP support.

## Integration Points
This file is the build-time integration surface for `cmm.c` in this work item and for KVM-related MM helpers used by the s390 virtualization code.

## Risks
The main risk is config-dependent omission of required helper objects. The `subst m,y` pattern for KVM is deliberate; changing it could break builds where KVM is modular but `gmap_helpers.o` must still be available.

## Test/Build Signals
Successful architecture MM builds across config combinations are the direct signal. Enabling `CONFIG_CMM` should specifically pull in `cmm.o`.
