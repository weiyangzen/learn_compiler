# Research: sources/linux/include/soc/nuvoton/clock-npcm8xx.h

## Purpose
This header defines the auxiliary-device wrapper used by Nuvoton NPCM8xx clock support. It packages a memory-mapped clock base pointer with an `auxiliary_device` so companion drivers can recover clock-specific state from the generic auxiliary bus object.

## Important APIs/Data Structures
`struct npcm_clock_adev` contains `void __iomem *base` and `struct auxiliary_device adev`. The inline helper `to_npcm_clock_adev()` uses `container_of()` to convert an `auxiliary_device` pointer back to its containing `npcm_clock_adev`.

## Control Flow
There is no complex flow. Driver code receives an `auxiliary_device`, calls `to_npcm_clock_adev()`, and then uses the returned wrapper to access the register base and auxiliary-device metadata.

## Dependencies
The file includes `<linux/auxiliary_bus.h>` for `struct auxiliary_device` and `<linux/container_of.h>` for `container_of()`. It also uses the `__iomem` annotation.

## Integration Points
It integrates clock/reset or SoC support split across platform and auxiliary devices. The wrapper allows an auxiliary child driver to share the parent-provided NPCM8xx clock register base without defining a new bus-specific API.

## Risks
The helper assumes the passed `auxiliary_device` is embedded in `struct npcm_clock_adev`; using it with another auxiliary device type corrupts pointer interpretation. Lifetime and mapping validity are managed by the producer, not this header.

## Test/Build Signals
Build signals are successful auxiliary clock driver compilation. Runtime signals include auxiliary device probe, valid `base` use for register access, and absence of crashes during conversion from `auxiliary_device`.
