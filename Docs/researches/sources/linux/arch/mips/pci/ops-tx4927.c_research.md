# Research: sources/linux/arch/mips/pci/ops-tx4927.c

## Purpose
Implements PCI config access, controller initialization, status reporting, and error handling for the Toshiba TX4927/TX4938 PCI controller family.

## Important APIs/Data Structures
Key exports are `get_tx4927_pcicptr`, `tx4927_pcibios_setup`, `tx4927_pcic_setup`, `tx4927_report_pcic_status`, `tx4927_dump_pcic_settings`, and `tx4927_pcierr_interrupt`. `tx4927_pci_ops` is the config backend. `pcicptrs[]` maps `pci_controller` instances to controller register blocks. `tx4927_pci_opts` stores user-tunable timeout/GBWC parameters.

## Control Flow
Config reads/writes map a `pci_bus` to its controller register block, program `g2pcfgadrs`, access `g2pcfgdata` in an endianness-safe way, and check for master aborts. `tx4927_pcic_setup` is the large init routine: it records the controller pointer, installs `tx4927_pci_ops`, programs GB<->PCI mappings, enables initiator spaces, configures interrupts and timeouts, optionally enables the internal arbiter, and turns on PCI command bits. Error-reporting helpers decode status registers into log strings, while `tx4927_pcierr_interrupt` logs, clears, or panics depending on the global error action. A final quirk can reconfigure arbiter behavior for a specific ISA bridge.

## Dependencies
Depends heavily on `struct tx4927_pcic_reg` layout, TXX9 PCI board state, IRQ infrastructure, and low-level raw MMIO accessors.

## Integration Points
This file is both a config-space backend and the controller bring-up layer for TX4927/TX4938 systems. Board setup code calls `tx4927_pcic_setup`, while normal PCI enumeration uses the registered `pci_ops`.

## Risks
It has the highest hardware-coupling density in this subset: register programming covers windows, arbitration, timeouts, interrupt masks, and endianness flags. A small mistake can break probing, DMA windows, or error recovery globally. The optional bridge quirk also mutates arbiter policy late in boot.

## Test/Build Signals
Useful signals are successful enumeration through the configured mappings, stable interrupt/error handling, meaningful status dumps during fault injection, and functioning devices both with internal and external arbitration setups.
