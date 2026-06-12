# Research: sources/linux/drivers/pinctrl/pinctrl-at91.h

## Purpose
`pinctrl-at91.h` is a register-offset definition header for Atmel/Microchip AT91 Parallel I/O Controller blocks. It does not implement logic; it centralizes the PIO register map used by AT91 pinctrl/GPIO/IRQ code elsewhere.

## Important APIs/Data Structures
- Register offset macros cover PIO enable/disable/status, output direction/data, input filters, interrupts, multi-driver mode, pull-up/pull-down, peripheral mux select, debouncing, output write enable, extra interrupt modes, Schmitt trigger, drive strength, and slew rate registers.
- Variant-specific offsets include `SAMA5D3_PIO_DRIVER*`, `AT91SAM9X5_PIO_DRIVER*`, and `SAM9X60_PIO_*`.
- `PIO_SCDR_DIV` defines the slow-clock debounce divider mask.

## Control Flow
There is no runtime control flow in this header. Consumers include it to calculate MMIO offsets before issuing reads, writes, or bit updates against PIO register windows.

## Dependencies
The file has only include guards and macro definitions. Its practical dependencies are implicit: AT91 pinctrl/GPIO drivers must use these offsets with Linux MMIO helpers and the relevant SoC register layout.

## Integration Points
- Provides the register vocabulary for AT91 pinctrl and GPIO drivers.
- Constants align pinmux, pin configuration, IRQ, debounce, drive-strength, and slew-rate operations with the hardware manual.

## Risks
- The same offsets alias different names on older/newer variants, such as `PIO_ASR`/`PIO_ABCDSR1` and `PIO_BSR`/`PIO_ABCDSR2`; callers must know the target controller generation.
- Variant-specific drive and slew offsets are not interchangeable across SoCs.
- Header-only changes can silently break all AT91 users if offsets or masks are wrong.

## Test/Build Signals
- Build signal is compiler use by AT91 pinctrl/GPIO code; this header has no standalone object.
- Useful validation is an AT91 kernel build plus runtime pinmux, GPIO direction/value, bias, debounce, IRQ, and drive/slew checks on affected SoC variants.
