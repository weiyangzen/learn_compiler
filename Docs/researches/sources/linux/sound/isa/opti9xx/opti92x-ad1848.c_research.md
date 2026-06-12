# Research: sources/linux/sound/isa/opti9xx/opti92x-ad1848.c

## Purpose
`opti92x-ad1848.c` is the shared ALSA implementation for OPTi 82C92x and 82C93x ISA sound cards. Depending on compile-time defines, it builds AD1848, CS4231, or OPTi93x variants, configuring the OPTi mixer-controller, WSS codec, optional MPU-401, OPL3/OPL4, and variant-specific mixer/interrupt behavior.

## Important APIs/Data Structures
`struct snd_opti9xx` stores ALSA card pointer, hardware ID, password, MC base resources, optional indirect MC index, WSS codec pointer, password register, spinlock, WSS base, and IRQ. Important functions include `snd_opti9xx_init()`, MC read/write/masked write helpers, `snd_opti9xx_configure()`, optional `snd_opti93x_mixer()` and `snd_opti93x_interrupt()`, controller read-check/detect, PnP resource extraction, common `snd_opti9xx_probe()`, ISA/PnP probe, suspend/resume, and module init/exit.

## Control Flow
Non-PnP ISA probe auto-finds MPU port, IRQs, and DMA channels when module parameters request auto values, then allocates a card, detects the OPTi chip by iterating supported hardware IDs, and calls common probe. PnP probe activates audio and optional MPU/MC devices, maps PnP driver data to a hardware ID, initializes and validates the controller, then calls common probe. Common probe configures WSS base/IRQ/DMA/MPU bits, creates a WSS codec, adds PCM/mixer/timer depending on variant, requests a custom interrupt for OPTi93x, creates optional MPU-401 and OPL3/OPL4 devices, names the card, and registers it.

## Dependencies
The file depends on Linux ISA/PnP/I/O/DMA APIs and ALSA WSS, MPU-401, OPL3, OPL4, TLV, and initval APIs. Compile-time symbols `CS4231` and `OPTi93X` significantly change code paths, module description, DMA handling, codec hardware type, mixer controls, interrupts, and PnP IDs.

## Integration Points
`opti92x-cs4231.c` and `opti93x.c` include this file with defines to produce separate modules. The Makefile maps those variants to distinct Kconfig symbols. WSS, MPU-401, OPL3/OPL4, and ALSA card registration are the runtime integration surfaces.

## Risks
The same static module parameters are used for one card, and the PnP path sets a single `snd_opti9xx_pnp_is_probed` flag. Resource validation is partly warning-and-skip for invalid ports/IRQs/DMAs, so misconfiguration may proceed with incomplete programming. The captured source has duplicated `break` and duplicated `possible_irqs` declaration in some conditional paths, which are worth compiler verification. OPTi93x uses a custom IRQ handler and indirect MC index setup, increasing variant-specific risk.

## Test/Build Signals
Build signals must cover all three compile modes: base AD1848, `CS4231`, and `OPTi93X`. Runtime signals include successful MC read-check, WSS PCM creation, optional timer for CS4231, OPTi93x custom mixer replacement, optional MPU/OPL devices, and correct suspend/resume reconfiguration.
