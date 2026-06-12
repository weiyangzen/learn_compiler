# Research: sources/linux/arch/powerpc/include/asm/ps3gpu.h

## Purpose
Provides a small PS3 GPU helper layer that wraps LV1 `gpu_context_attribute` calls in descriptive inline functions and defines the shared mutex used to serialize GPU access against video mode changes.

## Important APIs/data structures
The header defines LV1 context-attribute constants for display sync/flip and framebuffer setup/blit/close operations, the `L1GPU_FB_BLIT_WAIT_FOR_COMPLETION` flag, and the public `ps3_gpu_mutex`. The executable API is a set of inline wrappers: `lv1_gpu_display_sync()`, `lv1_gpu_display_flip()`, `lv1_gpu_fb_setup()`, `lv1_gpu_fb_blit()`, and `lv1_gpu_fb_close()`.

## Control flow
Callers lock `ps3_gpu_mutex`, choose the right inline wrapper for the desired operation, and the wrapper forwards its arguments to `lv1_gpu_context_attribute()` with the correct attribute selector. Mode-setting and framebuffer paths compose these primitives into larger sequences.

## Dependencies
The header depends on Linux mutex support and on `asm/lv1call.h` for the raw hypervisor call. It assumes the existence of a valid LV1 GPU context handle and correct surrounding resource setup.

## Integration points
It is used by PS3 graphics and framebuffer code that must synchronize GPU command submission with mode changes and display updates. The wrappers make the LV1 attribute ABI less error-prone for higher-level PS3 display code.

## Risks
The wrappers are thin, so they do not validate sequencing, buffer lifetime, or parameter ranges. Incorrect ordering of setup, blit, sync, flip, and close calls can produce display corruption or hypervisor errors even though each individual call is well-formed.

## Test/build signals
Build validation is straightforward because the header mostly contributes constants and inline wrappers. Runtime confidence requires successful mode changes, synchronized flips, working blits, and correct serialization of concurrent GPU and display-control paths.
