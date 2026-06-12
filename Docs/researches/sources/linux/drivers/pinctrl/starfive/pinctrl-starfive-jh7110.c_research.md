# Research: sources/linux/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.c

## Purpose
This is the shared StarFive JH7110 pinctrl, pinmux, pinconf, GPIO, IRQ, and PM core used by the SYS and AON controller instance files.

## Important APIs/Data Structures
The core operates on `struct jh7110_pinctrl` and `struct jh7110_pinctrl_soc_info` from the companion header. Pinmux cells are decoded by helpers for DIN, DOUT, DOEN, function, and pin number. Pad configuration fields cover position, Schmitt, slew, pull-down, pull-up, drive strength, and input enable. The exported APIs are `jh7110_set_gpiomux()`, `jh7110_pinctrl_probe()`, `jh7110_from_irq_desc()`, and `jh7110_pinctrl_pm_ops`.

## Control Flow
`jh7110_pinctrl_probe()` retrieves instance match data, allocates state and optional save buffer, maps registers, gets optional clock and mandatory reset, deasserts reset, enables the clock, builds a pinctrl descriptor, registers pinctrl, configures a gpio chip, attaches an irq chip, gets the parent IRQ, registers the gpio chip, and enables pinctrl.

`jh7110_dt_node_to_map()` dynamically registers generic pinctrl groups and functions from DT child nodes. Each child must provide `pinmux`; each pinmux cell becomes a pin and stored group data. Optional generic pinconf properties add config maps.

`jh7110_set_mux()` walks the stored group pinmux data and calls the instance's `jh7110_set_one_pin_mux()` callback. `jh7110_set_gpiomux()` performs shared DOUT/DOEN and optional GPI register read-modify-write under a raw spinlock.

Pinconf operations read and write padcfg registers through the instance's `jh7110_get_padcfg_base()` callback. GPIO operations set direction by combining padcfg and mux programming. IRQ operations mask, unmask, ack, and set type through the instance-provided IRQ register bases. PM late suspend/resume saves and restores a linear register window.

## Dependencies
The core depends on pinctrl generic group/function helpers, generic pinconf, gpiolib and gpiolib IRQ helpers, reset and clock APIs, OF match data, platform resources, MMIO, mutexes, and raw spinlocks. It depends on SYS/AON instance files for valid pin tables, register masks, callbacks, and IRQ status handlers.

## Integration Points
SYS and AON platform drivers pass `struct jh7110_pinctrl_soc_info` through OF match data. Device tree pinctrl states use JH7110 binding `pinmux` cells and generic pinconf properties. GPIO consumers use the registered gpiochip; IRQ consumers use the gpiochip irq domain.

## Risks
Several operations intentionally return success when an instance lacks a padcfg base, making unsupported pinconf requests effectively no-ops. Drive strength rounds to one of 2, 4, 8, or 12 mA. The PM save/restore assumes a contiguous 32-bit register window of `nsaved_regs`; any write-sensitive register inside that window could be restored unexpectedly. IRQ ack toggles bits in clear registers, so register semantics must match the assumed write-one-clear sequence.

## Test/Build Signals
Build should cover SYS-only, AON-only, and combined configurations. Runtime validation should confirm pinctrl state parsing, mux programming through instance callbacks, GPIO direction/value, pinconf get/set for supported pads, all IRQ trigger modes, and suspend/resume register preservation.
