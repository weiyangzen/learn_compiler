# Research: sources/linux/arch/sparc/include/asm/parport_64.h

## Purpose
Implements SPARC64 parport DMA compatibility shims and the ECPP platform-device probe/remove logic for EBUS-attached parallel ports.

## Important APIs/Data Structures
- Local DMA bookkeeping `struct sparc_ebus_info`, `sparc_ebus_dmas[]`, and `dma_slot_map`.
- DMA compatibility helpers: `request_dma`, `free_dma`, `enable_dma`, `disable_dma`, `clear_dma_ff`, `set_dma_mode`, `set_dma_addr`, `set_dma_count`, `get_dma_residue`.
- Device lifecycle functions `ecpp_probe`, `ecpp_remove`, and `parport_pc_find_nonpci_ports`.
- OF match table `ecpp_match`.

## Control Flow
Probe checks whether the parent is already a DMA node; if not, it allocates a synthetic DMA slot, maps EBUS DMA registers, registers DMA support, programs the NS87303 for ECP mode, and then calls `parport_pc_probe_port()`. Remove undoes the registration, mapping, and slot allocation.

## Dependencies
- Includes OF/platform headers, EBUS DMA support, `ns87303.h`, and PROM definitions.
- Optionally defines a DMA spinlock under `CONFIG_PARPORT_PC_FIFO`.

## Integration Points
SPARC64 parallel-port support on EBUS systems uses this file to satisfy the generic `parport_pc` expectations even though SPARC64 lacks ISA DMA APIs.

## Risks
Resource sequencing is delicate: failed probe paths must unwind mapped regs, registered DMA, IRQ enablement, and slot bits correctly. Misprogramming the SuperIO config breaks ECP/EPP operation.

## Test/Build Signals
Build signal is successful `parport_pc` integration on SPARC64. Runtime signals are discoverable parallel ports, working DMA transfers, and clean remove/unload behavior.
