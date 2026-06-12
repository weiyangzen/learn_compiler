# Research: sources/linux/arch/mips/alchemy/devboards/bcsr.c

## Purpose
This file abstracts the CPLD-backed board-control/status registers shared by most DB/PB1xxx Alchemy development boards. It also implements the DB1200/PB1200-style cascaded IRQ mux that routes CPLD interrupt sources into Linux IRQs.

## Important APIs/Data Structures
- `bcsr_init()` maps register IDs to KSEG1 MMIO addresses and initializes per-register spinlocks.
- Exported accessors: `bcsr_read()`, `bcsr_write()`, and `bcsr_mod()`.
- IRQ support entry point: `bcsr_init_irq(int csc_start, int csc_end, int hook_irq)`.
- Internal structures include `bcsr_regs[]`, `bcsr_virt`, and `bcsr_csc_base`.

## Control Flow
Board setup calls `bcsr_init()` with the physical base of the CPLD register blocks. Later consumers use the accessor functions, which serialize per-register access and handle 16-bit MMIO writes with explicit barriers. On boards that use the CPLD interrupt mux, `bcsr_init_irq()` masks and acknowledges all sources, installs a per-line `irq_chip` for the child range, and chains the parent IRQ into `bcsr_csc_handler()`. The chained handler reads `INTSTAT`, finds the first active bit with `__ffs`, and forwards it to the generic IRQ core.

## Dependencies
- Board register layout and IDs from `<asm/mach-db1x00/bcsr.h>`.
- Linux IRQ-core/chained-IRQ APIs.
- Raw I/O accessors and spinlocks.

## Integration Points
Almost all Alchemy board files depend on this layer for board identity, LEDs, reset lines, card-detect bits, and interrupt muxing. It is the hardware-specific coordination point between generic drivers and the development-board CPLD.

## Risks
- The chained IRQ handler forwards only the first set bit, so heavy interrupt storms rely on retriggering to service additional pending sources.
- Address selection depends on whether a register lives in the first or second CPLD block; wrong board offsets would corrupt unrelated control lines.
- Per-register locking avoids tearing but does not provide multi-register transactional semantics.

## Test/Build Signals
- Build success requires the IRQ and DB1x00 BCSR headers.
- Runtime signals include correct board ID reads, LED/reset control, and delivery of CPLD-backed interrupts such as PCMCIA or MMC insert/eject events.
