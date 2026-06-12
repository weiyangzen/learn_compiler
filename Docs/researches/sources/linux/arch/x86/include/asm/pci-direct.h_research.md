# Research: sources/linux/arch/x86/include/asm/pci-direct.h

## Purpose
Declares the raw direct-PCI configuration-space accessors used during early boot before the normal PCI core and bus abstractions are available.

## Important APIs/Data Structures
- `read_pci_config*()` and `write_pci_config*()` expose byte/word/dword access by explicit bus, slot, function, and register offset.
- `early_pci_allowed()` is the policy gate that tells early boot code whether it is safe to attempt raw config-space transactions.

## Control Flow
There is no inline logic here; control is entirely in the callers, which choose width-specific helpers and usually guard them with `early_pci_allowed()` before the PCI subsystem is fully initialized.

## Dependencies
- Includes: `<linux/types.h>`.
- Externally supplied state or entry points referenced directly: `extern u32 read_pci_config(u8 bus, u8 slot, u8 func, u8 offset)`, `extern u8 read_pci_config_byte(u8 bus, u8 slot, u8 func, u8 offset)`, `extern u16 read_pci_config_16(u8 bus, u8 slot, u8 func, u8 offset)`, `extern void write_pci_config(u8 bus, u8 slot, u8 func, u8 offset, u32 val)`, `extern void write_pci_config_byte(u8 bus, u8 slot, u8 func, u8 offset, u8 val)`, `extern void write_pci_config_16(u8 bus, u8 slot, u8 func, u8 offset, u16 val)`.
- Callable surface visible from this header includes `read_pci_config`, `read_pci_config_byte`, `read_pci_config_16`, `write_pci_config`, `write_pci_config_byte`, `write_pci_config_16`, `early_pci_allowed`.

## Integration Points
- Consumed by x86 early-quirk and platform-setup paths that need to inspect or poke devices before the generic PCI stack is online.

## Risks
- These interfaces bypass normal PCI locking and discovery layers, so misuse can conflict with firmware assumptions or hit devices too early.

## Test/Build Signals
- Relevant coverage includes early boot paths that run PCI quirks or chipset detection before full PCI enumeration.
