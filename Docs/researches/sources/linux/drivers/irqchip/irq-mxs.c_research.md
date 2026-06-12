# Research: sources/linux/drivers/irqchip/irq-mxs.c

## Purpose
This driver supports the Freescale MXS ICOLL interrupt collector and the Alphascale ASM9260 variant. It creates a top-level interrupt domain and installs the architecture IRQ handler that reads the active interrupt number from hardware.

## Important APIs/Data Structures
`enum icoll_type` distinguishes MXS ICOLL from ASM9260 ICOLL. `struct icoll_priv` stores register pointers for vector, level ack, control, status, interrupt enable registers, optional clear registers, and type. `mxs_icoll_chip` and `asm9260_icoll_chip` provide variant-specific mask/unmask behavior.

## Control Flow
`icoll_of_init()` maps the MXS register block, assigns offsets, resets the block with `stmp_reset_block()`, creates a 128-entry domain, and installs `icoll_handle_irq()`. `asm9260_of_init()` maps ASM9260 offsets, enables IRQs, manually initializes priority/level registers, creates the ASM9260-sized domain, and installs the same handler. The handler reads the active IRQ number, writes it to the vector register, and forwards it to the domain. Mask/unmask writes either one register per hwirq on MXS or packed bit fields plus clear registers on ASM9260.

## Dependencies
It depends on OF address mapping, irqdomains, ARM exception handling, STMP reset helpers, MMIO accessors, and ASM9260 register definitions from `alphascale_asm9260-icoll.h`.

## Integration Points
`IRQCHIP_DECLARE` binds `"fsl,icoll"` and `"alphascale,asm9260-icoll"`. This controller becomes the primary interrupt handler through `set_handle_irq()`.

## Risks
Global `icoll_priv` and `icoll_domain` assume a single active ICOLL. The handler trusts the status register to contain a valid hwirq. ASM9260 layout requires careful packed bit calculations in `icoll_intr_bitshift()`.

## Test/Build Signals
Signals include successful top-level handler registration, reset or manual initialization depending on variant, correct mask/unmask register writes, and active-vector dispatch for all supported hwirqs.
