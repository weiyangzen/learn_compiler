# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_6_0_d.h

## Purpose
This header is the DCE 6.0 register-address map for the AMD DRM display engine. It provides preprocessor constants for indexed registers and MMIO registers used by display, audio-over-display, VGA compatibility, DisplayPort AUX, timing, scaler, line-buffer, cursor, graphics-plane, and debug blocks. The file is data-only: it names hardware addresses so driver code can issue reads and writes through AMDGPU register access helpers without embedding numeric offsets at each call site.

## Important APIs/Data Structures
There are no C functions, structs, enums, or executable APIs. The important interface is the macro namespace.

`ix*` macros define indexed register numbers, including legacy VGA-style `ATTR*`, `CRT*`, `GRA*`, `SEQ*` registers, Azalia codec endpoint indices, DisplayPort AUX debug indices, sink-description entries, and assorted debug selector values.

`mm*` macros define memory-mapped register offsets. The header has 4,510 `#define` entries: 317 `ix*` indexed constants, 4,192 `mm*` MMIO constants, and the include-guard macro. Major groups include `mmCRTC*` timing/control registers, `mmDCP*` display pipe registers, `mmDIG*` digital encoder registers, `mmDP*` DisplayPort link and AUX registers, `mmAFMT*` audio infoframe registers, `mmAZALIA*` HD-audio controller and codec registers, `mmDCIO*` I/O and PHY support registers, `mmDCCG*` display clock controls, `mmDMIF*` display memory interface registers, `mmSCL*` scaler registers, `mmLB*` line-buffer registers, and VGA compatibility names.

Many symbols are intentional aliases. For example, generic names such as `mmDC_LB_MEM_SIZE`, `mmPRIORITY_A_CNT`, and `mmSCL_HORZ_FILTER_INIT_RGB_LUMA` share values with instance-specific names such as `mmLB0_*` or `mmSCL0_*`, while later instances use related offsets for pipes 1 through 5.

## Control Flow
This header does not contain control flow. Its values participate in driver control flow when included by display initialization, mode-setting, hotplug, audio, power-management, and debug code. Typical use is: select a register macro, pass it to a register read/write helper, optionally combine it with companion mask/shift definitions from adjacent headers, and sequence the access according to the target hardware block.

The replicated pipe layout implies higher-level loops can program per-pipe resources by choosing the corresponding instance macro family. Base aliases generally represent pipe 0 or a canonical block address, while suffixed families such as `CRTC0` through `CRTC5`, `DCP0` through `DCP5`, `DIG0` through `DIG5`, `DP0` through `DP5`, `SCL0` through `SCL5`, and `LB0` through `LB5` expose the per-instance addresses used by multi-display hardware.

## Dependencies
The file depends only on the C preprocessor and its own include guard, `DCE_6_0_D_H`. Semantically, it depends on the DCE 6.0 hardware register specification and on the surrounding AMDGPU display register infrastructure.

Practical users usually need companion headers in the same generated register set for bit masks, shifts, and higher-level register abstractions. This file supplies addresses only; it does not describe field widths, valid values, reset values, ordering requirements, or polling semantics.

## Integration Points
The constants integrate with AMD DRM/AMDGPU display code that configures CRTC timing, display planes, scalers, line buffers, DisplayPort links, digital encoders, audio packets, Azalia endpoints, AUX transactions, clocks, backlight PWM, VGA emulation, and debug/test interfaces.

The `mm*` constants are intended for normal MMIO register helpers, while `ix*` constants are intended for indexed register paths where the driver writes an index register and then accesses a data register. The file also provides stable symbolic names for generated tables, debug dumps, register tracing, and ASIC-specific code paths that need to distinguish DCE 6.0 from other display-engine generations.

## Risks
The main risk is treating these numeric constants as self-describing. A wrong macro can still compile but access the wrong hardware register, and many aliases intentionally share the same numeric value, so duplicate-value checks alone cannot identify mistakes. Instance-specific families also make copy/paste errors easy: programming `CRTC0` when the active pipe is `CRTC3`, or mixing a generic base alias with a nonzero instance, can create display corruption or silent no-op behavior.

Because the header contains addresses but not masks, callers must pair it with the correct field definitions for the same ASIC generation. Using a DCE 6.0 address with masks from another generation risks preserving or overwriting the wrong bits. Indexed-register constants require special care because they are not interchangeable with MMIO offsets despite looking like ordinary small integers.

## Test/Build Signals
Build coverage mainly proves that included symbols exist and that the header guard prevents multiple definition problems. It does not validate that an offset is correct for the hardware.

Useful runtime signals include successful display bring-up across all pipes, stable mode-setting, correct cursor and plane updates, working DisplayPort AUX/DDC transactions, functioning HDMI/DP audio via AFMT/Azalia paths, clean hotplug handling, valid backlight PWM behavior where applicable, and register dumps matching expected DCE 6.0 offsets. Negative signals include hangs during register polling, link training failures, audio endpoint misconfiguration, incorrect pipe selection, or debug traces showing accesses to an address family from the wrong display instance.
