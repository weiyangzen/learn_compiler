# Research: sources/linux/arch/arm/include/asm/mach/pci.h

## Purpose
Defines the ARM machine-layer interface for `pci.h`, allowing board or platform code to plug machine-specific behavior into generic ARM code.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `pci_common_init_dev`, `pci_common_init`, `iop3xx_pci_setup`, `iop3xx_pci_preinit`, `iop3xx_pci_preinit_cond`, `dc21285_setup`, `dc21285_preinit`, `dc21285_postinit`.
- Important data structures include structs `pci_sys_data`, `pci_ops`, `pci_bus`, `pci_host_bridge`, `device`, `hw_pci`.
- Notable macros or constants include `__ASM_MACH_PCI_H`.
- Extern symbols referenced or declared here include `iop3xx_ops`, `dc21285_ops`, `pci_map_io_early`, `iop3xx_pci_setup`, `iop3xx_pci_preinit`, `iop3xx_pci_preinit_cond`, and 3 more.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_PCI`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `pci_common_init_dev`, `pci_common_init`, `iop3xx_pci_setup`, `iop3xx_pci_preinit`, and 4 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/ioport.h`.
- Struct-level dependencies visible here include `pci_sys_data`, `pci_ops`, `pci_bus`, `pci_host_bridge`, `device`, `hw_pci`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_PCI`.

## Integration Points
- Integration is platform-facing: machine descriptors, board support code, and early boot setup consume this interface to attach platform-specific behavior to generic ARM paths.
- Key integration hooks visible in this file are `iop3xx_ops`, `dc21285_ops`, `pci_map_io_early`, `iop3xx_pci_setup`, `iop3xx_pci_preinit`, `iop3xx_pci_preinit_cond`, `dc21285_setup`, `dc21285_preinit`, and 3 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_MACH_PCI_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
