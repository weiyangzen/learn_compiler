# Research: sources/linux/drivers/gpu/drm/radeon/radeon_reg.h

## Purpose

`radeon_reg.h` is a large register-definition header for older Radeon GPU families and shared command processor packet formats. It names MMIO, PLL, PCI config, display, memory-controller, 2D, 3D/TCL, texture, command processor, GART, TV-out, scratch, and helper bitfield constants used by Radeon driver code to program hardware. The file explicitly warns that it was converted from `r128_reg.h` and still needs auditing for Radeon correctness.

## Important APIs/Data Structures

- The file does not define C functions or structures. Its API is the macro namespace of register offsets, masks, shifts, bit values, packet constants, and extraction helpers.
- Included generation-specific register headers are `r300_reg.h`, `r500_reg.h`, `r600_reg.h`, `evergreen_reg.h`, `ni_reg.h`, `si_reg.h`, and `cik_reg.h`, making this header an umbrella for multiple Radeon eras.
- Memory and bus constants include `RADEON_MC_AGP_LOCATION`, `RADEON_MC_FB_LOCATION`, AGP/PCI/PCIe capability and command fields, `RADEON_BUS_CNTL`, and PCIe GART registers.
- Display and BIOS scratch constants cover CRTC/display on/off state, DPMS, panel scaling, rotation, palettes, PPLLs, TV PLLs, TV timing, overlay/capture, VIP bus, and RS400 display request/watermark registers.
- Rendering constants cover 2D brush/ROP/scissor/dst-cache registers, 3D render backend state, texture formats/filtering/blending, TCL/light/material/viewport state, vertex formats, and R200/R300 variants.
- Command processor constants include CP ring/CSQ registers, packet type masks and packet opcodes, vertex control bits, and helper macros such as `RADEON_CP_PACKET_GET_TYPE`, `RADEON_CP_PACKET_GET_COUNT`, `R100_CP_PACKET0_GET_REG`, and `R600_CP_PACKET0_GET_REG`.

## Control Flow

There is no runtime control flow in this header. Driver C files include it and use the constants to form register reads/writes, command processor packets, bitfield encodings, and packet decoders. Conditional behavior is represented only indirectly by family-specific macro prefixes and comments.

## Dependencies

The direct dependencies are the generation-specific register headers it includes. The constants are consumed by low-level Radeon code that has access to MMIO/PLL/PCI register accessors, command submission/ring builders, display programming paths, memory controller setup, and acceleration state emitters. Because it is a preprocessor-only header, it depends on includers to provide the code that interprets offsets as MMIO, PLL, PCI config, or packet fields.

## Integration Points

- Hardware initialization and reset code uses bus, memory controller, soft-reset, scratch, and GART definitions.
- Display and modesetting code uses CRTC, BIOS scratch, DPMS, PLL, palette, TV-out, watermark, and vblank-related definitions.
- Acceleration and command submission code uses 2D/3D state registers, texture/ROP/depth/stencil constants, CP packet opcodes, and packet parsing helpers.
- Power and clock code can use PLL/SCLK/MCLK and clock-gating bit definitions.
- Debug, validation, and packet parsing paths can use the packet type and opcode extraction macros at the end of the file.

## Risks

- The file's own FIXME states that some definitions may be inherited from Rage 128 and incorrect for Radeon, so blindly reusing old macros can encode wrong hardware behavior.
- The namespace mixes many generations and blocks in one file. Similar names, duplicate-looking offsets, and family-specific prefixes create a risk of using a constant on the wrong ASIC generation.
- Many macros are raw numeric encodings without type safety; incorrect shifts, masks, or unit assumptions will compile but may program invalid hardware state.
- Comments identify multiple register spaces such as PCI, PLL, VGA, and MMIO. Passing a register to the wrong accessor class is a plausible integration bug.
- This header is broad and heavily shared; edits can have large build and runtime blast radius across display, memory, command submission, and acceleration paths.

## Test/Build Signals

- Build signals are broad compile coverage of Radeon driver files that include this header, especially across older R100/R200/R300 paths and newer included-generation paths.
- Static validation should look for macro redefinition warnings, missing included headers, and packet helper misuse.
- Runtime validation requires hardware or emulator coverage for modesetting, suspend/resume, command submission, 2D/3D acceleration, AGP/PCIe GART setup, TV-out/overlay where supported, and command packet decoding.
- For any change to this file, useful signals include absence of GPU hangs, clean ring tests, correct display bring-up, stable memory controller/GART behavior, and no new register access warnings in kernel logs.
