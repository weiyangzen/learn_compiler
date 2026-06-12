# Research: sources/linux/include/video/pmagb-b-fb.h

## Purpose
`pmagb-b-fb.h` defines TURBOchannel PMAGB-B Smart Frame Buffer resource offsets, SFB video timing register offsets/fields, video base fields, and Bt459 RAMDAC byte-register offsets.

## Important APIs/Data Structures
Resource offsets cover option ROM, SFB ASIC, general-purpose outputs, Bt459 RAMDAC, framebuffer memory, and address-space size. SFB register offsets cover horizontal/vertical video setup, video base, TURBOchannel clock count, and video clock count. Shift/mask macros define back porch, sync pulse, front porch, active pixels/scan lines, and video base row address. Bt459 offsets mirror address low/high, data window, and colormap window.

## Control Flow
The driver maps the PMAGB-B resource, programs SFB video horizontal/vertical registers by composing fields with the shift/mask constants, sets video base row address, uses clock-count registers for timing, updates general-purpose outputs if needed, and programs the Bt459 palette through byte-wide access windows.

## Dependencies
The header is self-contained and macro-only. Consumers provide MMIO resource mapping and register access helpers.

## Integration Points
It integrates with PMAGB-B framebuffer mode setup, SFB ASIC timing programming, framebuffer memory mapping, Bt459 palette handling, and TURBOchannel platform resource management.

## Risks
SFB timing fields require correct shifting and masking; raw pixel counts must be converted into the hardware's field representation. Bt459 byte registers are spaced by four bytes. Resource offsets are card-specific, and confusing PMAG-BA versus PMAGB-B layouts would target the wrong hardware block.

## Test/Build Signals
Build signals include successful PMAGB-B driver compilation. Runtime signals include correct video timing, stable clock count usage, visible framebuffer output, and working Bt459 colormap updates.
