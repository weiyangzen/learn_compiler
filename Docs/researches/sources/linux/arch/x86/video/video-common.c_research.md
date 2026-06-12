# Research: sources/linux/arch/x86/video/video-common.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/video/video-common.c`.

## Important APIs/Data Structures
- Key local symbols: video_is_primary_device
- Exposed or relied-on interfaces are informed by includes such as: linux/module.h, linux/pci.h, linux/sysfb.h, linux/vgaarb.h, asm/video.h

## Control Flow
- Primary callable units include: video_is_primary_device
- Iterative flow appears through explicit loops over entries, tables, or records.
- Functions generally validate inputs or machine state and then return translated status/results.

## Dependencies
- Direct includes: linux/module.h, linux/pci.h, linux/sysfb.h, linux/vgaarb.h, asm/video.h

## Integration Points
- Integrates with x86 early video selection and firmware/boot display ownership decisions.
- Notable local entry points or exported helpers include: video_is_primary_device

## Risks
- Behavior depends on architecture-specific invariants that are not strongly guarded by generic kernel abstractions.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_SCREEN_INFO
