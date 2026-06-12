# Research: sources/linux/arch/x86/include/asm/video.h

## Purpose
This header defines x86-specific video-memory protection and primary-device hooks, then layers the generic video helpers on top.

## Important APIs/data structures
- `pgprot_framebuffer(pgprot_t prot, unsigned long vm_start, unsigned long vm_end, unsigned long offset)` is the main x86-specific API. It adjusts framebuffer page protections.
- `video_is_primary_device(struct device *dev)` is declared when `CONFIG_VIDEO` is enabled and lets platform code identify the primary display device.
- `struct device` is forward-declared to keep the interface lightweight.
- The macro self-definitions preserve the function names for generic code that expects macro aliases.

## Control flow
The header itself is declarative. Callers use `pgprot_framebuffer()` when establishing framebuffer mappings, and optionally use `video_is_primary_device()` to make primary-device decisions when video support is built in.

## Dependencies
- Includes Linux integer types and x86 page definitions.
- Includes `asm-generic/video.h` after the x86 declarations so generic code sees the architecture overrides.
- Depends on `CONFIG_VIDEO` for the primary-device hook.

## Integration points
- Memory-mapping code for framebuffers integrates through `pgprot_framebuffer()`.
- Device-selection logic in video subsystems can query `video_is_primary_device()`.
- Generic video helpers consume the x86-specific declarations via the final `asm-generic/video.h` include.

## Risks
- Page-protection mistakes in `pgprot_framebuffer()` implementations can cause caching or correctness issues for mapped framebuffers.
- The optional `video_is_primary_device()` declaration means callers must respect `CONFIG_VIDEO` guards or rely on generic fallbacks.

## Test/build signals
- Build signal: framebuffer and generic video code should compile with the x86 override visible before the generic include.
- Runtime signal: framebuffer mappings should receive the expected page attributes, and primary-device selection should behave consistently on systems with multiple display-capable devices.
