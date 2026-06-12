# Research: sources/linux/arch/x86/pci/early.c

## Purpose
This file provides the minimal direct PCI config-space helpers used during very early x86 boot, before the normal PCI subsystem is fully initialized. It also exposes the policy check for whether early PCI probing is allowed.

## Important APIs/Data Structures
- `read_pci_config()`, `read_pci_config_byte()`, and `read_pci_config_16()` perform raw type-1 config reads through ports `0xCF8/0xCFC`.
- `write_pci_config()`, `write_pci_config_byte()`, and `write_pci_config_16()` perform the corresponding writes.
- `early_pci_allowed()` reports whether the current `pci_probe` policy enables early type-1 access and has not disabled it with `PCI_PROBE_NOEARLY`.

## Control Flow
Each read or write helper computes the type-1 config address from bus, slot, function, and register offset, writes it to `0xCF8`, then performs the width-specific data transfer through `0xCFC` plus the appropriate byte/word displacement. There is no locking or probing here because the file is intended for early boot contexts where the regular PCI synchronization layer is not yet in use.

`early_pci_allowed()` is a simple flag check that gates early host-bridge discovery users such as AMD and Broadcom quirk code.

## Dependencies
- Uses x86 port I/O helpers from `asm/io.h`.
- Depends on `pci_probe` flag definitions from `asm/pci_x86.h`.
- Shares the direct type-1 address convention with the later `direct.c` implementation.

## Integration Points
- Called by early native host-bridge discovery code such as `amd_bus.c` and `broadcom_bus.c`.
- Provides the raw early access layer used before `raw_pci_ops` and the generic PCI subsystem are fully established.

## Risks
- Because the file performs bare port I/O without the normal lock, it must stay restricted to true early-boot use.
- It assumes type-1 config access is the correct early mechanism; if platform policy is wrong, callers can probe invalid hardware state.
- There is no local validation of bus, slot, or offset arguments, so misuse by callers directly becomes malformed hardware cycles.

## Test/Build Signals
- Build inclusion is unconditional in the x86 PCI Makefile.
- The presence of `early_pci_allowed()` is the main contract for early native probing code.
- Functional validation is indirect: if early host-bridge discovery works on supported systems, these helpers are part of that success path.
