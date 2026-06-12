# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-type.h

## Purpose
Provides small packed image geometry and MMSYS control structures shared with MDP3 firmware/interface payloads. It is a low-level type header for crop, region, offset, mux, and mmsys register-control descriptions.

## Important APIs/Data Structures
Defines `IMG_MAX_HW_INPUTS`, `IMG_MAX_HW_OUTPUTS`, `IMG_MAX_PLANES`, and `IMG_MAX_COMPONENTS`. Data structures are `struct img_crop`, `struct img_region`, `struct img_offset`, `struct img_mux`, and `struct img_mmsys_ctrl`, all packed where layout matters.

## Control Flow
There is no executable flow. The types carry fixed-layout values between host code and firmware/configuration paths: crop rectangles with subpixel fields, regions, offsets, and lists of MMSYS mux register writes.

## Dependencies
Depends only on Linux fixed-width types. It is meant to be included by image IPI and MDP3 code that need stable C layouts.

## Integration Points
Used indirectly by MDP3 VPU and command parameter structures. `struct img_crop` is filled from `mdp_crop` in `mtk-mdp3-regs.c`, and `struct img_mmsys_ctrl` represents grouped multimedia system register changes used in component graph programming.

## Risks
The `__packed` layouts are ABI-like contracts; changing field order, type width, or maximum counts can break firmware interpretation. The max constants also size arrays in higher-level image parameter structures.

## Test/Build Signals
Build signal is successful inclusion by IPI-related code. Runtime validation is indirect: firmware accepts crop, offset, and MMSYS control payloads and produces valid component configurations.
