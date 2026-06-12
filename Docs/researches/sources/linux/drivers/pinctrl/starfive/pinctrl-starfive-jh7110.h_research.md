# Research: sources/linux/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.h

## Purpose
This header defines the shared contract between the JH7110 common core and the SYS/AON controller instance drivers.

## Important APIs/Data Structures
`struct jh7110_pinctrl` is per-controller runtime state: device, gpio chip, pinctrl GPIO range, raw spinlock, base address, pinctrl device, mutex, SoC info pointer, and saved register buffer.

`struct jh7110_gpio_irq_reg` describes interrupt register base offsets. `struct jh7110_pinctrl_soc_info` describes controller-specific pins, GPIO count, DOUT/DOEN/GPI/GPIOIN bases and masks, IRQ register layout, saved-register count, and callback hooks for mux, padcfg base lookup, chained IRQ handling, and hardware initialization.

Declared exported functions include `jh7110_set_gpiomux()`, `jh7110_pinctrl_probe()`, `jh7110_from_irq_desc()`, and `jh7110_pinctrl_pm_ops`.

## Control Flow
The header has no runtime logic. It enables SYS/AON files to provide static `jh7110_pinctrl_soc_info` records and platform drivers that use the shared probe and PM operations. At runtime, the common core calls the callback function pointers supplied through this structure.

## Dependencies
The header includes generic pinconf and pinmux definitions because the core and instance files share DT pinmux constants and pin configuration types. It also assumes platform, irq descriptor, gpio, and pinctrl types are available through including C files.

## Integration Points
This file is the ABI-like local interface for the JH7110 split driver design. Instance files depend on the structure layout to describe hardware differences, while the core depends on callbacks and masks to operate the correct registers.

## Risks
Callback pointers are optional in the structure, and the core often treats missing callbacks as no-op support. That makes partial instance descriptions compile and probe but possibly ignore requested features. Register masks and bases are unsigned and unvalidated here, so incorrect instance data can corrupt unrelated controller registers.

## Test/Build Signals
Successful compilation of `pinctrl-starfive-jh7110.c` with both SYS and AON users validates the header's type contract. Runtime signals come from instance probe, GPIO registration, mux application, IRQ dispatch, and PM ops exercising every callback field used by the core.
