# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cursor_plane.h

## Purpose
`vmwgfx_cursor_plane.h` defines the public cursor-plane interface used by vmwgfx KMS and related surface/command paths. It declares cursor update modes, cursor-plane state, cursor-plane object layout, supported DRM formats, and the cursor snooper/update hook prototypes implemented in `vmwgfx_cursor_plane.c`.

## Important APIs and Data Structures
- `vmw_cursor_plane_formats[]` exposes `DRM_FORMAT_ARGB8888` as the supported cursor plane format.
- `enum vmw_cursor_update_type` distinguishes no-op, legacy snooped cursor, guest-backed FIFO-only cursor, and MOB-backed cursor upload paths.
- `struct vmw_cursor_plane_state` stores per-state cursor update metadata: update type, change flags, optional cursor MOB, and legacy hotspot/id tracking.
- `struct vmw_cursor_plane` embeds `struct drm_plane` and caches three reusable cursor MOB buffer objects.
- `vmw_plane_to_vcp()` converts a base DRM plane pointer to the vmwgfx cursor plane container.
- Exported functions cover plane destruction, atomic check/update, framebuffer prepare/cleanup, cursor snooper creation, and cursor DMA snooping.

## Control Flow
This header does not implement logic, but it defines the state carried through the cursor-plane lifecycle. KMS setup creates a `struct vmw_cursor_plane`, atomic code stores cursor-specific data in `struct vmw_plane_state::cursor`, prepare/check/update/cleanup functions consume that state, and destroy releases cached MOBs through the implementation. Surface creation and command processing use the snooper declarations to bridge legacy surface DMA into cursor image updates.

## Dependencies
The header depends on SVGA3D command definitions for `SVGA3dCmdHeader`, DRM file/fourcc/plane types, Linux integer types, and forward declarations for vmwgfx BO, surface, user object, and private device structures. It is a narrow bridge between generic DRM plane code and vmwgfx's SVGA-specific cursor machinery.

## Integration Points
KMS code includes this header to register cursor plane hooks and allocate cursor plane objects. Surface management uses `vmw_cursor_snooper_create()` to attach legacy snooper storage for eligible surfaces. Command validation or DMA handling uses `vmw_cursor_cmd_dma_snoop()`/`vmw_kms_cursor_snoop()` style hooks to update snooped cursor images. The `vmw_cursor_plane_state` layout must remain aligned with `struct vmw_plane_state` in the KMS state definitions.

## Risks
- The header declares `changed` and `surface_changed` flags in `struct vmw_cursor_plane_state`; if implementation code stops updating or consuming them consistently, they can become misleading state.
- The cursor format list is currently ARGB8888 only, so userspace or KMS paths expecting broader cursor formats must convert before reaching this plane.
- The fixed three-entry MOB cache is part of the plane object contract; changing it affects cleanup, destroy, and memory reuse assumptions.
- The include guard comment says `VMWGFX_CURSOR_H` while the actual guard is `VMWGFX_CURSOR_PLANE_H`, a harmless but confusing maintenance detail.

## Test and Build Signals
Build signals include successful inclusion from KMS, surface, and command paths without circular dependency failures. Any changes to function prototypes should fail at compile time in hook registration or callers. Runtime coverage comes indirectly through cursor atomic commits, legacy cursor snooping, cursor plane destruction, and mixed framebuffer-backed cursor cases.
