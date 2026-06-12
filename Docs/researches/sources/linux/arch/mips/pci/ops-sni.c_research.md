# Research: sources/linux/arch/mips/pci/ops-sni.c

## Purpose
Implements two SNI PCI configuration-space backends: one for PCIMT hardware and one for PCIT hardware.

## Important APIs/Data Structures
Exports `struct pci_ops sni_pcimt_ops` and `struct pci_ops sni_pcit_ops`. Key helpers are `set_config_address`, `pcimt_read/write`, `pcit_set_config_address`, and `pcit_read/write`.

## Control Flow
The PCIMT path writes a type-1 config address to `PCIMT_CONFIG_ADDRESS`, rejects impossible root-bus device numbers, and then performs byte/word/dword I/O through `PCIMT_CONFIG_DATA`. The PCIT path uses x86-style ports `0xcf8/0xcfc`; on bus 0 it first probes whether a device answers by doing a config write and checking a status bit to avoid data bus errors, then proceeds with the requested access.

## Dependencies
Depends on SNI platform address constants and raw port-I/O helpers.

## Integration Points
These backends sit under `fixup-sni.c`, which handles IRQ routing. Board setup code chooses the appropriate ops structure for the underlying SNI machine.

## Risks
The two hardware paths have different safety rules, especially the PCIT root-bus probe used to prevent bus errors. Changes to probing order or low-level I/O behavior could make absent-device detection unsafe.

## Test/Build Signals
Runtime signals are safe scanning on root bus 0 without bus faults, correct config-space access on subordinate buses, and compatibility with the IRQ-routing logic in the paired fixup file.
