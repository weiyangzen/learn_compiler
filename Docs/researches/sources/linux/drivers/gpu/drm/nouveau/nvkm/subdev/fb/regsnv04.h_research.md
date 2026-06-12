# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/regsnv04.h

## Purpose
`regsnv04.h` provides NV04-era framebuffer register constants used by early Nouveau framebuffer code. It centralizes bit definitions for boot-time memory amount, width, type, and UMA flags.

## Important APIs/Data Structures
The file exposes preprocessor constants rather than functions. `NV04_PFB_BOOT_0` names the boot framebuffer register, with masks and enumerants for RAM amount, RAM width, RAM type, UMA enable, and UMA size. `NV04_PFB_CFG0` names the base framebuffer configuration register.

## Control Flow
There is no executable flow. Callers read or mask these constants into MMIO accesses to decode early GPU framebuffer configuration.

## Dependencies
The header is self-contained and uses only include guards. Its users depend on Nouveau MMIO helpers to actually read or write the named register addresses.

## Integration Points
It integrates old framebuffer sizing and memory-type detection paths with stable symbolic names for NV04 hardware registers.

## Risks
The constants are hardware-contract values; mistakes cause incorrect VRAM sizing or type decoding on legacy chips. The file does not validate combinations such as UMA plus discrete memory fields.

## Test/Build Signals
Build signal is successful inclusion by NV04 framebuffer code. Runtime signal is correct memory detection on NV04-class devices and absence of bogus VRAM sizing in debug logs.
