# Research: sources/linux/arch/sh/include/asm/pci.h

## Purpose
Declares SH PCI controller hooks, DMA translation helpers, and platform bus integration structures.

## Important APIs/Data Structures
- Primary callable routines include `register_pci_controller`, `pcibios_report_status`, `pcibios_enable_timers`, `pcibios_map_platform_irq`, `early_read_config_byte`, `early_read_config_word`, `early_read_config_dword`, `early_write_config_byte`, ....
- Key data structures or typed layouts include `struct pci_channel`.
- Important macros and constants include `__ASM_SH_PCI_H`, `pcibios_assign_all_busses()`, `HAVE_PCI_MMAP`, `ARCH_GENERIC_PCI_MMAP_RESOURCE`, `PCI_DISABLE_MWI`, `pci_domain_nr(bus)`.

## Control Flow
- The file's executable flow is concentrated in `register_pci_controller`, `pcibios_report_status`, `pcibios_enable_timers`, `pcibios_map_platform_irq`, `early_read_config_byte`, `early_read_config_word`, ..., which are the main entry points other SH code reaches.
- Accessor calls are usually inlined into drivers or platform code, so ordering, aliasing, and accessor width are all decided by this header's definitions.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_PCI`.
- Cross-file linkage is visible through extern declarations like `register_pci_controller`, `pcibios_report_status`, `early_read_config_byte`, `early_read_config_word`, `early_read_config_dword`, `early_write_config_byte`, `early_write_config_word`, `early_write_config_dword`, ....

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- Platform setup and drivers consume these I/O abstractions to reach SH memory-mapped or trapped devices with the right ordering.

## Risks
- I/O accessor mismatches can reorder or mis-size device transactions and are hard to validate without target hardware.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `register_pci_controller`, `pcibios_report_status`, `pcibios_enable_timers`, `pcibios_map_platform_irq`, `early_read_config_byte`, `early_read_config_word`, ....
- Driver probe and device I/O on the corresponding SH platform are the practical validation path for these accessors or register definitions.
- File shape signal: this header is 91 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
