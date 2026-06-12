# Research: sources/linux/arch/powerpc/sysdev/ipic.c

## Purpose
Implements the Freescale IPIC interrupt controller, including IRQ domain setup, per-source masking/acknowledgement, trigger-type programming for external interrupts, and suspend/resume state preservation.

## Important APIs/Data Structures
Major entry points are `ipic_init()`, `ipic_set_default_priority()`, `ipic_get_mcp_status()`, `ipic_clear_mcp_status()`, and `ipic_get_irq()`. The most important data is the large static `ipic_info[]` table that maps hardware source numbers to mask/ack/priority registers and bit positions, the singleton `primary_ipic`, the `struct ipic` object holding MMIO registers and the IRQ domain, and the level/edge `irq_chip` variants.

## Control Flow
`ipic_init()` translates the DT resource, allocates the controller object, creates a 128-entry linear IRQ domain, maps registers, configures spread mode and machine-check routing flags, sets the default domain, and initially masks all sources. Domain mapping installs the default level chip and then uses `irq_set_irq_type(..., IRQ_TYPE_NONE)` to normalize descriptor state. Runtime chip callbacks use `ipic_info[]` to find the relevant register bit, then mask, unmask, or acknowledge under a global raw spinlock. `ipic_set_irq_type()` only permits low-level and falling-edge modes and only programs edge behavior for external interrupt lines. Suspend/resume snapshots key registers via syscore hooks and restores them on resume.

## Dependencies
Depends on OF resource parsing, generic IRQ domains, PowerPC MMIO helpers, `asm/ipic.h`, deep-sleep detection from Freescale device support, and syscore registration.

## Integration Points
This file is the main interrupt-controller implementation for IPIC-based SoCs. Other platform code calls `ipic_init()`, uses `ipic_get_irq()` as the machine interrupt source, and may inspect or clear machine-check status through the exported helpers.

## Risks
The implementation is singleton-oriented and relies entirely on the correctness of the hand-built `ipic_info[]` table. Unsupported trigger types fail at runtime, and only some external sources are edge-configurable. Error unwinding during init is minimal, and suspend/resume only works if all relevant state was captured correctly.

## Test/Build Signals
There are no self-tests. Build coverage comes from IPIC-enabled PowerPC configs, and runtime health is indicated by domain creation, correct vector lookup from `IPIC_SIVCR`, and successful syscore registration.
