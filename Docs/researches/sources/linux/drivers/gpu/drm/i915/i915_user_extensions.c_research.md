# Research: sources/linux/drivers/gpu/drm/i915/i915_user_extensions.c

## Purpose
`i915_user_extensions.c` implements generic parsing for linked-list style i915 UAPI extension chains. It validates reserved fields and dispatches each extension by name to a caller-provided handler table.

## Important APIs/data structures
The exported function is `i915_user_extensions(struct i915_user_extension __user *ext, const i915_user_extension_fn *tbl, unsigned int count, void *data)`. It consumes UAPI `struct i915_user_extension` and a table of `i915_user_extension_fn` callbacks.

## Control flow
The parser walks `next_extension` until NULL, with a hard stack-depth/chain limit of 512. For each extension it checks `flags` and all `rsvd[]` entries are present and zero using `check_user_mbz()`, reads `name`, uses `array_index_nospec()` before table lookup, calls the handler if present, then reads and validates the next pointer before converting it back to a user pointer.

## Dependencies
It depends on Linux uaccess, nospec, scheduler signal headers, i915 UAPI DRM definitions, `i915_user_extensions.h`, and `i915_utils.h`.

## Integration points
IOCTL handlers with extensible UAPI structures use this helper to share validation and dispatch policy.

## Risks
User pointers can fault at every access. Reserved fields must stay zero for forward compatibility. Missing handlers or out-of-range names return `-EINVAL`, and overlong chains return `-E2BIG`. Pointer truncation is rejected via `overflows_type()`.

## Test/build signals
Build validates UAPI structure visibility. Runtime signals are IOCTL extension parsing errors (`-EFAULT`, `-EINVAL`, `-E2BIG`) and successful handler dispatch in extension-enabled IOCTL tests.
