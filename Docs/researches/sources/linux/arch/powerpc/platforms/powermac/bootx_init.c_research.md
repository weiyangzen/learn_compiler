# Research: sources/linux/arch/powerpc/platforms/powermac/bootx_init.c

## Purpose
Implements the early handoff from Apple BootX into the PowerPC kernel on 32-bit PowerMac systems. It validates BootX metadata, sets up early text output, converts the BootX device tree into flattened device tree form, and prepares boot parameters for the real kernel entry.

## Important APIs/Data Structures
Key routines are `bootx_init()`, `bootx_flatten_dt()`, `bootx_scan_dt_build_strings()`, `bootx_scan_dt_build_struct()`, `bootx_add_chosen_props()`, and `bootx_add_display_props()`. Important state includes the incoming `boot_infos_t *bootx_info`, temporary string-table bounds, the chosen-node offset, and the display-path buffer used to synthesize `/chosen` and display properties.

## Control Flow
`bootx_init()` relocates GOT state, validates BootX version and architecture expectations, fixes display metadata, optionally initializes boot text, flattens the BootX device tree into an FDT-style blob, adds synthetic chosen/display/ramdisk properties, and finally transfers control to the main kernel start path. Tree flattening itself is a two-pass process: one pass interns strings, the second emits the structural tokens and property payloads.

## Dependencies
Depends on BootX-specific structures from `asm/bootx.h`, early text support from `btext`, OF flattening conventions, relocation helpers, and the special compile flags enforced by the directory `Makefile`. It runs before normal kernel initialization, so it avoids many ordinary runtime facilities.

## Integration Points
This file is the bridge between Apple’s BootX loader environment and the generic PowerPC kernel boot path. The generated flattened device tree becomes the input consumed by later OF and machine-discovery code throughout the platform.

## Risks
This is highly fragile early-boot code: mistakes in relocation, structure walking, or synthetic property generation can prevent the kernel from booting at all. It also carries compatibility branches for older BootX versions and display quirks, so regressions may only affect legacy loader combinations.

## Test/Build Signals
Build signal is successful compilation with the required PIC/no-stack-protector/no-tracing settings. Runtime signal is successful boot on BootX-loaded PowerMac systems, visible early text output when enabled, correct ramdisk and chosen-node synthesis, and valid flattened device-tree handoff to the main kernel.
