# Research: sources/linux/drivers/gpu/drm/display/drm_dp_helper_internal.h

## Purpose

`drm_dp_helper_internal.h` is a small private header for the DRM display helper implementation. It centralizes the internal AUX character-device hooks used by DisplayPort helper code and provides no-op inline fallbacks when the AUX chardev feature is not enabled.

The header is intentionally narrow: it forward-declares `struct drm_dp_aux` and hides the `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV` split from C files that need to initialize, tear down, register, or unregister AUX devnodes.

## Important APIs/Data Structures

- `struct drm_dp_aux`: forward declaration used as the argument type for per-AUX devnode registration functions.
- `drm_dp_aux_dev_init()`: initializes global AUX devnode support when `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV` is enabled; otherwise inline returns `0`.
- `drm_dp_aux_dev_exit()`: tears down global AUX devnode support when enabled; otherwise inline no-op.
- `drm_dp_aux_register_devnode(struct drm_dp_aux *aux)`: registers a userspace-visible AUX devnode for one AUX channel when enabled; otherwise inline returns `0`.
- `drm_dp_aux_unregister_devnode(struct drm_dp_aux *aux)`: unregisters one AUX devnode when enabled; otherwise inline no-op.

## Control Flow

- The header uses a single compile-time branch around `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`.
- In the enabled branch, it declares external functions that must be implemented by the AUX devnode code.
- In the disabled branch, it defines static inline stubs. Callers can unconditionally invoke the init/exit/register/unregister hooks without adding their own preprocessor conditionals.
- The expected caller flow is global init via `drm_dp_aux_dev_init()`, per-AUX registration via `drm_dp_aux_register_devnode(aux)`, per-AUX cleanup via `drm_dp_aux_unregister_devnode(aux)`, and global exit via `drm_dp_aux_dev_exit()`.

## Dependencies

- The header has an MIT SPDX tag and a traditional include guard `DRM_DP_HELPER_INTERNAL_H`.
- It intentionally avoids including the full DP helper header by using only a forward declaration for `struct drm_dp_aux`.
- It depends on the build configuration symbol `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV` to choose real declarations vs inline stubs.

## Integration Points

- `drm_dp_helper.c` uses `drm_dp_aux_register_devnode()` and `drm_dp_aux_unregister_devnode()` in `drm_dp_aux_register()` and `drm_dp_aux_unregister()` so AUX registration can expose or hide a userspace devnode without duplicating config checks.
- The display-helper module init/exit path can use `drm_dp_aux_dev_init()` and `drm_dp_aux_dev_exit()` to manage the global chardev facility.
- MST or other DP helper code that creates remote AUX channels can use the same register/unregister hooks, keeping local and remote AUX devnode handling behind one internal interface.

## Risks

- The stub functions all report success or no-op behavior. Callers must not rely on devnode existence unless the feature is enabled.
- Because this is an internal header, function declarations must remain synchronized with the real AUX devnode implementation. Signature drift would break builds only in the enabled configuration.
- The header deliberately exposes only a forward declaration; adding fields or inline logic that needs the full `struct drm_dp_aux` definition would force broader includes and could create include-order problems.
- Register/unregister ordering matters for callers: if real devnode registration succeeds and a later step fails, callers must unregister the devnode to avoid leaked userspace state.

## Test/Build Signals

- Build coverage must include both `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV=y/m` and disabled configurations. The enabled case validates that the declared functions are defined and linked; the disabled case validates that the inline stubs keep callers buildable.
- There is no runtime logic in the disabled branch beyond returning success/no-op.
- For enabled builds, useful validation is that AUX registration can create the devnode, later unregister it, and that global init/exit are paired by the display helper module lifecycle.
