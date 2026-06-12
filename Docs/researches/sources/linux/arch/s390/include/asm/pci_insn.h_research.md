# Research: sources/linux/arch/s390/include/asm/pci_insn.h

## Purpose
Defines the raw s390 PCI instruction interface: status codes, function information block layouts, interrupt information block layouts, and low-level load/store/modify operations.

## Important APIs/data structures
Important elements are `ZPCI_PCI_ST_*` status codes, `ZPCI_CC_*` condition codes, `struct zpci_fib`, `struct zpci_diib`, `struct zpci_cdiib`, `struct zpci_aipb`, `union zpci_sic_iib`, the static key `have_mio`, and APIs `zpci_mod_fc()`, `zpci_refresh_trans()`, `zpci_load()`, `zpci_store()`, `zpci_barrier()`, and `zpci_set_irq_ctrl()`.

## Control flow
At runtime, higher layers build a request from handle/address-space/length, then issue low-level load/store or function-control operations through these helpers. Interrupt setup similarly packages the right IIB variant and sends it through `zpci_set_irq_ctrl()`.

## Dependencies
Depends on jump labels for MIO capability gating and on PCI I/O-layer consumers that translate generic accesses into these primitives.

## Integration points
This file is the lowest software layer under `asm/pci_io.h` and much of the wider zPCI stack in `asm/pci.h`. It also interacts with DMA refresh and interrupt-registration code.

## Risks
These helpers sit at the hardware instruction boundary. Status-code interpretation, request encoding, and FIB/IIB layouts must be exact. Errors will look like mysterious PCI load/store failures, blocked functions, or bad interrupt behavior.

## Test/build signals
Signals come from successful MMIO, interrupt registration, and translation refresh on real devices. Because `have_mio` is a static key, configuration- and hardware-specific testing matters.
