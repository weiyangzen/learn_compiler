# Research: sources/linux/arch/x86/include/asm/pci-functions.h

## Purpose
Lists the conventional PCI BIOS function numbers used by the legacy x86 PCI BIOS interface.

## Important APIs/Data Structures
- The macros encode the classic BIOS calls such as `PCIBIOS_PCI_BIOS_PRESENT`, `PCIBIOS_FIND_PCI_DEVICE`, and the `READ/WRITE_CONFIG_*` operations.
- Routing and interrupt-programming opcodes (`PCIBIOS_GET_ROUTING_OPTIONS`, `PCIBIOS_SET_PCI_HW_INT`) document the BIOS ABI surface that older x86 code can still reference.

## Control Flow
Purely declarative: callers use the constants when issuing PCI BIOS service calls through the legacy firmware interface.

## Dependencies
- Includes: none.
- Configuration gates visible in this header: `CONFIG_BYTE`, `CONFIG_WORD`, `CONFIG_DWORD`.

## Integration Points
- Consumed by BIOS-oriented PCI code and by any compatibility layer that still needs the conventional function numbering.

## Risks
- These values are ABI, not policy; changing them would break the firmware contract outright rather than just alter kernel behavior.

## Test/Build Signals
- Compile-time validation is generally enough. Runtime relevance exists only for legacy BIOS-backed PCI paths.
