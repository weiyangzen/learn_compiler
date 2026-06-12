# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_shader.c

## Purpose
Implements vmwgfx shader resources for guest-backed and DX command-buffer-managed shaders. It handles shader creation/destruction ioctls, guest-memory binding, DX cotable tracking, scrub/unscrub behavior, and command-buffer add/remove paths.

## Important APIs/data structures
Important structures are `vmw_shader`, `vmw_user_shader`, and `vmw_dx_shader`. Key APIs include `vmw_shader_define_ioctl()`, `vmw_shader_destroy_ioctl()`, `vmw_compat_shader_add()`, `vmw_shader_remove()`, `vmw_dx_shader_add()`, `vmw_dx_shader_cotable_list_scrub()`, and `vmw_shader_lookup()`. Resource behavior is encoded in `vmw_gb_shader_func` and `vmw_dx_shader_func`.

## Control flow
User shader define allocates a user-visible resource, initializes guest-backed shader metadata, validates shader type and size, creates a TTM base object, and returns a handle. Guest-backed create/bind/unbind/destroy paths emit SVGA3D shader commands and manage backup BO storage. DX shaders are added from command-buffer definitions, keyed by shader id/type, tied to a context and cotable, and marked committed or removed through commit notifications. Scrub removes device-side definitions while preserving enough state to restore when needed.

## Dependencies
Depends on TTM placement, vmwgfx binding/BO/driver/resource-private headers, command-buffer resource managers, SVGA3D shader and DX command formats, and user object handling.

## Integration points
Used by execbuf command validation and shader ioctls. It plugs into the common resource manager in `vmwgfx_resource.c` and cooperates with cotable/context binding code so shader state can be restored or destroyed safely.

## Risks
Shader keys pack type and user id, so range checks must match SVGA shader type limits. DX commit notifications must stay synchronized with command submission; stale committed flags or cotable list entries can lead to double destroy or leaked shader state.

## Test/build signals
Build coverage is vmwgfx with 3D support. Runtime signals include successful shader define/destroy ioctls, execbuf shader define/remove validation, context eviction/scrub recovery, and no device errors from duplicate shader IDs.
