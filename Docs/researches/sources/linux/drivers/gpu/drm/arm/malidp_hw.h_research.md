# Research: sources/linux/drivers/gpu/drm/arm/malidp_hw.h

## Purpose
Defines the Mali-DP hardware abstraction contract shared by the driver, CRTC, plane, writeback, and IRQ code. It hides DP500/DP550/DP650 register-map differences behind common structures and function pointers.

## Important APIs/Data Structures
- Layer IDs such as `DE_VIDEO1`, `DE_GRAPHICS1`, `DE_VIDEO2`, `DE_SMART`, and `SE_MEMWRITE`.
- `struct malidp_format_id`, `struct malidp_layer`, `struct malidp_hw_regmap`, `struct malidp_hw`, and `struct malidp_hw_device`.
- `struct malidp_se_config` describes scaler input/output sizes, phases, coefficient selection, and source plane.
- Inline MMIO helpers `malidp_hw_read()`, `malidp_hw_write()`, `malidp_hw_setbits()`, and `malidp_hw_clearbits()`.
- Helper declarations for IRQ setup, format ID lookup, bpp, pitch alignment, scaler coefficient selection, and enhancer coefficients.

## Control Flow
The header itself only provides inline helpers. Runtime flow is defined by the function-pointer table in `struct malidp_hw`: probe queries hardware, CRTC modesetting enters/leaves config mode, atomic commit toggles config-valid, plane checks query rotation memory, scaling commits set coefficients, and writeback calls memory-write hooks.

## Dependencies
- Register definitions from `malidp_regs.h`.
- Linux bit operations and clock/videomode forward declarations.
- DRM modifier constants for AFBC definitions.

## Integration Points
- `malidp_hw.c` instantiates `malidp_device[]` for supported variants.
- `malidp_drv.c` selects the variant and manages clocks in `struct malidp_hw_device`.
- `malidp_crtc.c`, `malidp_planes.c`, and `malidp_mw.c` depend on this interface rather than hard-coding variant registers.

## Risks
- `malidp_hw_read()` and write helpers warn when `pm_suspended` is set but still perform access, so PM ordering remains important.
- Pitch alignment changes with rotation and bus alignment; callers must pass the correct rotated flag.
- AFBC valid-bit macros and modifier list define the userspace-visible modifier contract.

## Test/Build Signals
- Build catches mismatched hook signatures and missing declarations.
- Runtime signals include absence of PM-suspended MMIO warnings, correct scaler coefficient choice, correct pitch alignment for dumb buffers and planes, and variant-specific probe success.
