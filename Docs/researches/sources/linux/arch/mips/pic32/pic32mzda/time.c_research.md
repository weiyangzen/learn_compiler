# Research: sources/linux/arch/mips/pic32/pic32mzda/time.c

## Purpose
This file initializes the PIC32MZDA timer/clocksource side of the MIPS port. It determines the compare interrupt mapping for the core timer and sets the MIPS high-precision timer frequency from a peripheral-bus clock.

## Important APIs/data structures
- `pic32_infra_match[]`: OF match table for the infrastructure node carrying the core-timer IRQ.
- `pic32_xlate_core_timer_irq()`: resolves the timer interrupt from DT or falls back to a default mapping.
- `get_c0_compare_int()`: architecture hook returning the timer IRQ.
- `plat_time_init()`: timer initialization entry point.

## Control flow
`get_c0_compare_int()` delegates to `pic32_xlate_core_timer_irq()`, which looks up the `"microchip,pic32mzda-infra"` node, attempts `irq_of_parse_and_map(node, 0)`, and falls back to creating a mapping for a default interrupt number if lookup fails. `plat_time_init()` reads peripheral-bus clock 7 via `pic32_get_pbclk(7)`, initializes OF clocks, logs the computed CPU clock, sets `mips_hpt_frequency` to half that rate, and invokes `timer_probe()`.

## Dependencies
- OF clock and IRQ helpers.
- PIC32 early clock helper `pic32_get_pbclk()`.
- Generic MIPS timer hooks and `timer_probe()`.

## Integration points
- Supplies the architecture’s timer interrupt and frequency information.
- Uses the DT infrastructure node to bind the core-timer interrupt into Linux IRQ space.

## Risks
- If the infrastructure DT node is missing, the fallback mapping may not match real hardware wiring.
- The logged “CPU Clock” is actually derived from PBCLK7, so the naming assumes that bus reflects the CPU-related timer frequency contract for this platform.

## Test/build signals
- Boot log `CPU Clock: ...MHz` confirms timer initialization ran.
- Correct timer interrupts and stable scheduler timekeeping validate both the IRQ translation and `mips_hpt_frequency` calculation.
