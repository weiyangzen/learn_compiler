# Research: sources/linux/drivers/gpio/gpio-kempld.c

## Purpose
This driver exposes GPIO functionality in Kontron PLD devices. It supports input/output direction, bulk get/set, PLD version-dependent output registers, dynamic pin-count detection, and optional nested interrupt handling.

## Important APIs/Data Structures
`struct kempld_gpio_data` owns the gpiochip, parent PLD data, selected output-level register, IRQ mutex, and cached interrupt enable/type registers. Register constants describe direction, level, status, event polarity/edge, IRQ enable, and output-level offsets. Key APIs include GPIO bit operations, `kempld_gpio_pincount`, IRQ mask/unmask/type/bus-lock callbacks, and `kempld_gpio_irq_handler`.

## Control Flow
Probe verifies PLD spec revision, selects `KEMPLD_GPIO_OUT_LVL` for newer PLDs or `KEMPLD_GPIO_LVL` for older ones, sets gpiochip callbacks, detects pin count by probing event register behavior, optionally initializes IRQ support from BIOS-configured or module-parameter IRQ, then registers the chip. IRQ bus sync writes cached event and enable registers to hardware.

## Dependencies
It depends on `linux/mfd/kempld.h`, parent PLD mutex/read/write APIs, platform data for legacy GPIO base, threaded IRQ support, and gpiolib.

## Integration Points
The platform alias is `kempld-gpio`. It is a child of a KEMPLD MFD device and uses shared PLD locking via `kempld_get_mutex`/`kempld_release_mutex`. A `gpio_irq` module parameter can override the BIOS IRQ.

## Risks
IRQ state is cached and committed only during bus sync, so lock discipline is important. Pin-count detection temporarily clears and restores an event register. Older PLD revisions share level and output state registers, which affects read/write semantics.

## Test/Build Signals
Build signals are MFD API availability and platform-driver registration. Runtime validation should cover PLD revision rejection, output register selection, bulk get/set paths, pin-count detection, no-IRQ configurations, IRQ type programming for all supported edge/level modes, and threaded nested IRQ dispatch.
