# Research: sources/linux/include/pcmcia/soc_common.h

## Purpose
`soc_common.h` defines shared structures for SoC-oriented PCMCIA socket drivers. It wraps the generic `pcmcia_socket` with platform-specific GPIO, regulator, clock, timing, and low-level operation hooks.

## Important APIs/Data Structures
- `struct pcmcia_state` describes sampled card status bits: detect, ready, battery/IO status, write protect, and voltage sense.
- `struct soc_pcmcia_regulator` tracks a regulator pointer and on/off state for Vcc and Vpp.
- `struct soc_pcmcia_socket` embeds `struct pcmcia_socket` and adds SoC socket number, clock, resource windows, GPIO status lines, reset/bus-enable GPIOs, regulators, IRQ state, CPU frequency notifier, poll timer, list linkage, and driver data.
- `struct pcmcia_low_level` is the hardware callback table for initialization, shutdown, state sampling, socket configuration, suspend/resume, timing, and optional CPU frequency changes.

## Control Flow
An SoC socket driver supplies `pcmcia_low_level` operations and instantiates `soc_pcmcia_socket` objects. The common layer calls `hw_init`, samples `socket_state`, applies `configure_socket`, enables status IRQs via `socket_init`, and disables hardware in `socket_suspend` or `hw_shutdown`. Timing callbacks allow the low-level driver to override default access timing calculations.

## Dependencies
The header includes `pcmcia/ss.h` and references Linux clocks, GPIO descriptors, regulators, timers, resources, notifier blocks, and CPU frequency structures. Several of these are forward-referenced here and supplied by implementation files.

## Integration Points
This file sits between board/SoC-specific PCMCIA electrical control and the generic socket services in `ss.h`. It maps GPIO status events and voltage control into `pcmcia_socket` state transitions and resource mappings.

## Risks
Status array indices are defined by macros (`SOC_STAT_CD`, `SOC_STAT_BVD1`, etc.); incorrect indexing can invert card-detect or voltage behavior. Regulator state must stay synchronized with actual hardware state. CPU frequency timing callbacks are conditional and can be missed in builds without `CONFIG_CPU_FREQ` coverage.

## Test/Build Signals
Build signals are SoC PCMCIA drivers compiling against this header with their platform GPIO/regulator dependencies. Runtime signals include clean card detect IRQs or polling, correct voltage selection, successful socket registration, stable suspend/resume, and timing recalculation during CPU frequency changes.
