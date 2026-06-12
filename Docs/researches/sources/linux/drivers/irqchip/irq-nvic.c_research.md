# Research: sources/linux/drivers/irqchip/irq-nvic.c

## Purpose
This file implements ARMv7-M NVIC support for Cortex-M systems. It creates a generic-chip IRQ domain for external NVIC interrupts and installs the exception entry handler that decodes the active vector number.

## Important APIs/Data Structures
The global `nvic_irq_domain` stores the linear domain. Generic chips are allocated in 32-IRQ banks, with enable and disable registers at `NVIC_ISER` and `NVIC_ICER`. `NVIC_MAX_IRQ` caps the final bank at the architectural 496 external interrupt limit.

## Control Flow
`nvic_of_init()` reads the number of interrupt banks from `V7M_SCS_ICTR`, maps the NVIC register block, caps total interrupts, creates the domain, allocates generic chips, programs each bank's register base and mask/unmask callbacks, disables all interrupts, clears priorities to zero, and installs `nvic_handle_irq()`. The handler reads `V7M_SCB_ICSR`, subtracts 16 from the active exception number, and forwards that hwirq into the domain.

## Dependencies
It depends on ARMv7-M system control block definitions, OF address parsing, irqdomain generic chips, and ARM exception handler registration.

## Integration Points
Registered by `IRQCHIP_DECLARE(armv7m_nvic, "arm,armv7m-nvic", nvic_of_init)`. Consumers use onecell interrupt specs translated by `irq_domain_translate_onecell`.

## Risks
The handler assumes an external interrupt is active; system exceptions below vector 16 would underflow the hwirq calculation. EOI is a no-op because exception return completes interrupt handling. Priority initialization writes zero for all exposed IRQ priority bytes.

## Test/Build Signals
Signals include correct bank count detection, generic chip allocation per 32 IRQs, all interrupts disabled at init, onecell mapping, and active vector dispatch through the domain.
