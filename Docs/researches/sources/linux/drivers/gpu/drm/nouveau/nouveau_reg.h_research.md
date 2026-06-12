# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_reg.h

## Purpose
`nouveau_reg.h` is a register-definition header for older Nouveau display, FIFO, framebuffer, graph, timer, bus, and NV50 display hardware blocks.

## Important APIs/Data Structures
The file contains `#define` constants and bit masks for MMIO offsets and fields, including PFB boot/debug/tile registers, RAMHT fields, DMA object classes, user channel PUT/GET/REF registers, PMC interrupts/enables, PBUS/PCI registers, PTIMER, PGRAPH state/error/context registers, FIFO command bits, hotplug/I2C/AUX registers, NV50 PDISPLAY CRTC/DAC/SOR/cursor/user registers, and PWM/DP control fields.

## Control Flow
There is no executable control flow. Driver implementation files include the header and combine these constants with MMIO read/write helpers.

## Dependencies
The file has no includes and depends only on C preprocessor use. Consumers must know the target chipset/register block and use the appropriate generation-specific constants.

## Integration Points
Older display, VGA, BIOS, backlight, FIFO, and graph code can use these constants to program or inspect hardware registers. It also overlaps conceptually with rules-ng register descriptions noted by the file comment.

## Risks
Register definitions are generation-specific and partially imported; using an NV04/NV50 constant on the wrong chipset can corrupt unrelated hardware state. Some fields are named `UNK`, indicating incomplete documentation. Duplicate or partial definitions can drift from newer generated register sources.

## Test/Build Signals
Build signals are compile-time resolution of register names in consumer files. Runtime validation requires hardware tests for modeset, hotplug, AUX/DP, FIFO, graph error handling, and backlight/PWM behavior on affected generations.
