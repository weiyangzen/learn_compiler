# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbc.c

## Purpose
Implements i915 Frame Buffer Compression (FBC), a display power-saving feature that stores a compressed copy of the scanout buffer in stolen memory and lets hardware compress/decompress transparently. The file owns FBC instance lifetime, platform-specific register programming, atomic eligibility checks, frontbuffer invalidation/flush reactions, dirty-rect support, FIFO-underrun shutdown, and debugfs reporting.

## Important APIs/Data Structures
- `struct intel_fbc_funcs` abstracts per-generation hooks: `activate`, `deactivate`, `is_active`, `is_compressing`, `nuke`, `program_cfb`, and optional false-color control.
- `struct intel_fbc_state` is the hardware-programming state cache: selected plane, compressed framebuffer stride/size, fence metadata, override stride, interval, and dirty rectangle.
- `struct intel_fbc` is the private instance with `lock`, stolen-memory nodes, active/flip/underrun flags, compression limit, function table, and no-FBC reason.
- Public APIs include `intel_fbc_atomic_check()`, `intel_fbc_pre_update()`, `intel_fbc_post_update()`, `intel_fbc_update()`, `intel_fbc_disable()`, `intel_fbc_invalidate()`, `intel_fbc_flush()`, `intel_fbc_init()`, `intel_fbc_cleanup()`, `intel_fbc_sanitize()`, dirty-rect helpers, underrun helpers, and debugfs registration.

## Control Flow
Initialization sanitizes the module parameter, creates one FBC object per runtime FBC bit, assigns generation-specific function tables, allocates stolen-node wrappers, and initializes the system-cache lock. Atomic check walks new plane states and records `plane_state->no_fbc_reason` for unsupported configurations. Update flow disables/reuses/enables an FBC instance: allocate stolen compressed FB if needed, update cached state, program workarounds and CFB registers, optionally enable system cache, then activate after plane updates.

Frontbuffer writes call `intel_fbc_invalidate()`, which marks busy bits and deactivates FBC unless the origin is a flip/cursor update. Flush clears busy bits and either nukes the compressed buffer or reactivates FBC. FIFO underrun IRQs queue work that permanently disables FBC until `intel_fbc_reset_underrun()` clears the state for testing.

## Dependencies
Uses display register helpers (`intel_de_*`), stolen memory and fence services from the parent layer, display runtime/platform feature macros, plane/CRTC atomic state, DRM format/rect helpers, frontbuffer origin definitions, workqueues, mutexes, debugfs, and tracing.

## Integration Points
Called from atomic modeset/plane update paths, frontbuffer tracking, FIFO underrun IRQ handling, display init/sanitize/cleanup, and debugfs setup. It interacts with primary-plane ownership through `plane->fbc`, with stolen memory allocation, with DSB dirty-rect programming, and with display workarounds selected by platform.

## Risks
FBC is highly platform-specific; incorrect stride, tiling, format, fence, or stolen-memory limit handling can cause corruption or underruns. Lock ordering matters because `fbc->lock` is outer relative to stolen memory locking. Flip-nuke optimization must only be used when old/new hardware state is equivalent. Underrun handling intentionally disables all FBC instances because bad watermarks can be catastrophic with compression active.

## Test/Build Signals
Build coverage requires the i915 display driver with FBC support and all referenced platform macros/registers. Runtime signals are debugfs `i915_fbc_status`, optional `i915_fbc_false_color`, DRM debug/error logs for no-FBC reasons, underrun logs, and IGT-style tests that toggle `enable_fbc`, trigger frontbuffer writes, flips, dirty rectangles, suspend/resume, and underrun reset paths.
