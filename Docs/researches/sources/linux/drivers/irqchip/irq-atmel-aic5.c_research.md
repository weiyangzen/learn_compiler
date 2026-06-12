# Research: sources/linux/drivers/irqchip/irq-atmel-aic5.c

## Purpose
`irq-atmel-aic5.c` implements the later Atmel/Microchip AIC5 controller variants, supporting up to 128 interrupt sources selected through the SSR register. It adapts the common AIC helpers to AIC5's indirect source-selection register model.

## Important APIs/Data Structures
- `aic5_domain` is the singleton domain.
- `aic5_handle()` dispatches IVR/ISR results.
- `aic5_mask()`, `aic5_unmask()`, `aic5_retrigger()`, and `aic5_set_type()` select a source in `SSR` before touching control registers.
- `smr_cache` optionally saves source mode registers across suspend.
- SoC init wrappers provide per-compatible IRQ counts.

## Control Flow
The compatible-specific init function chooses an IRQ count and calls `aic5_of_init()`. The common helper creates a rounded 32-line generic-chip domain; the driver then installs AIC5 callbacks on each chip, initializes every source vector, masks and clears all lines, and registers `aic5_handle()` as the root IRQ handler. Runtime operations take the first chip lock because all generic chips share one physical register bank.

## Dependencies
The file depends on OF irqchip init, ARM IRQ entry, generic irq chips, Atmel common helpers, and optional PM support.

## Integration Points
Compatible strings cover SAMA5D2, SAMA5D3, SAMA5D4, SAM9X60, and SAM9X7. Fixup tables call shared RTC/RTT cleanup for relevant machines.

## Risks
AIC5 register access is indirect; missing lock coverage around `SSR` would corrupt concurrent operations. `smr_cache` allocation only exists for SAMA5D2 PM. IRQ count mismatches can expose unused domain slots.

## Test/Build Signals
Build with Atmel/Microchip ARM platforms and PM variants. Runtime signals include correct domain size per SoC, stable trigger/priority programming, wake-capable suspend/resume, and no spurious root IRQ loops.
