# Research: sources/linux/arch/arm/include/asm/pci.h

## Purpose
Defines ARM-specific constants, types, and helper interfaces for pci.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `pci_proc_domain`.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `ASMARM_PCI_H`, `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, `pcibios_assign_all_busses`, `HAVE_PCI_MMAP`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`.
- Extern symbols referenced or declared here include `pcibios_min_io`, `pcibios_min_mem`, `pcibios_report_status`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_PCI_DOMAINS`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `pci_proc_domain` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `asm/mach/pci.h`.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_PCI_DOMAINS`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `pcibios_min_io`, `pcibios_min_mem`, `pcibios_report_status`, `pci_proc_domain`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `ASMARM_PCI_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
