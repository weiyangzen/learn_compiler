# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/clc37e.h

## Purpose
`clc37e.h` defines the NVC37E window/channel class ABI for display surfaces. It covers update, semaphore and notifier control, surface geometry and storage, pixel formats, color processing, composition, color keying, present control, and interlocks with core/cursor/window state.

## Important APIs/data structures
The class starts with `NVC37E_UPDATE`, including `INTERLOCK_WITH_WIN_IMM`. Semaphore methods configure control offset, acquire/release values, and semaphore DMA context. Notifier methods bind notifier DMA and select write versus write-awaken behavior.

Surface methods define output size, storage block height and layout, format/color-space/range/gamma/CSC/clamp/swap flags, per-plane pitches, per-plane ISO DMA handles, offsets, source points, input/output sizes, input LUT, 3x4 CSC coefficients, composition controls, constant alpha, factor selection, key min/max ranges, and present control. Interlock methods synchronize with core, up to eight cursors, and up to 32 windows.

## Control flow
There are no functions. A typical hardware sequence binds semaphore/notifier memory if needed, describes the source surface and planes, sets color conversion/LUT/composition controls, configures present timing, sets interlock flags, and writes `UPDATE`. Semaphore acquire/release methods provide explicit synchronization around the update path.

## Dependencies
The header has no includes and is guarded by `_clC37e_h_`. It depends on display window method submission, DMA context handles for surfaces/LUTs/semaphores/notifiers, color pipeline conventions, and interlock semantics shared with the display core class.

## Integration points
This header integrates with window/plane programming in a display stack. It is where framebuffer format selection, planar YUV layout, CSC, input LUT, alpha blending, color keying, source/destination scaling rectangles, and presentation timing are translated into NVC37E method payloads.

## Risks
Many fields interact: format must agree with plane count, pitch, offsets, color space, range, and UV ordering. CSC and LUT state can change color output globally for a window. Incorrect composition factor selection or key ranges can make a plane invisible or blend incorrectly. Interlock and semaphore misuse can break atomic updates or deadlock. Width/height fields differ between methods, so callers must respect each bit width rather than reuse one generic packer.

## Test/build signals
Compilation is the only static signal. Runtime testing should cover RGB and planar YUV formats, block-linear and pitch layouts, color spaces 601/709/2020, limited/full range, CSC and input LUT, alpha and color-key composition, semaphore acquire/release, present interval modes, and interlocked multi-window updates.
