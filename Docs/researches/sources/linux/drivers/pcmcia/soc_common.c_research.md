# Research: sources/linux/drivers/pcmcia/soc_common.c

## Purpose
Implements shared PCMCIA socket services for integrated SoC controllers such as SA11xx and PXA2xx, including GPIO/status handling, timing state, socket callbacks, resource registration, polling, and sysfs status output.

## Important APIs/data structures
Exports `soc_pcmcia_regulator_set()`, `soc_common_pcmcia_get_timing()`, `soc_pcmcia_request_gpiods()`, `soc_pcmcia_init_one()`, `soc_pcmcia_add_one()`, and `soc_pcmcia_remove_one()`. It operates on `struct soc_pcmcia_socket`, `struct pcmcia_low_level`, `struct soc_pcmcia_timing`, and `pccard_operations`.

## Control flow
Add-one claims static memory resources, remaps IO space, sets default timing, initializes hardware, fills `pcmcia_socket` fields, registers optional CPU frequency notifier, registers with Card Services, and creates a status sysfs file. Socket callbacks collect GPIO and board status, configure power/reset/bus-enable through low-level ops and GPIOs, adjust card IRQ type, and rewrite IO/memory map addresses into static SoC ranges. IRQs and a polling timer both call status checking, compute changed `SS_*` bits, and call `pcmcia_parse_events()`.

## Dependencies
Depends on GPIO, IRQ, timers, clocks, regulators, PCI IO remapping, CPU frequency optional support, and PCMCIA socket services.

## Integration points
Processor layers `sa11xx_base.c` and `pxa2xx_base.c` call into this file after filling resource ranges and timing callbacks. Board files provide the low-level hooks.

## Risks
The remove path calls `soc_common_pcmcia_config_skt()` after hardware shutdown, and comments note some low-level drivers dislike this. IRQ type toggling for card IRQs is approximate because ownership may belong to a client driver. Status is protected by a global spinlock.

## Test/build signals
Runtime signals include successful resource requests, IO remap, status sysfs creation, card events from IRQ/polling, and timing changes after map configuration or CPU frequency updates.
