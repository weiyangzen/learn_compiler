# Research: sources/linux/fs/overlayfs/params.h

## Purpose
`params.h` declares the overlayfs fs_context parsing interface and the temporary mount-context structures used between option parsing and superblock construction.

## Important APIs/Data Structures
It declares `ovl_parameter_spec[]`, `ovl_parameter_redirect_dir[]`, `OVL_MAX_STACK`, `struct ovl_opt_set`, `struct ovl_fs_context_layer`, and `struct ovl_fs_context`. Public functions are `ovl_init_fs_context()`, `ovl_free_fs()`, `ovl_fs_params_verify()`, `ovl_show_options()`, and `ovl_xino_mode()`.

## Control Flow
During `fsopen()`/mount setup, `ovl_init_fs_context()` creates `struct ovl_fs_context`; `params.c` fills its upper, work, and lower arrays; `super.c` consumes those paths and names while building `struct ovl_fs`; then fs_context cleanup drops any remaining temporary references.

## Dependencies
The header depends on `linux/fs_context.h` and `linux/fs_parser.h`, plus forward declarations of overlayfs config and fs-private types. It is included by `params.c` for implementation and `super.c` for mount construction.

## Integration Points
`struct ovl_fs_context` is the handoff contract from option parsing to `ovl_fill_super()`. The `set` substructure records which features were explicitly requested so verification can decide whether to auto-adjust defaults, warn, or reject conflicts.

## Risks
`OVL_MAX_STACK` limits user-visible lower layer count and must remain aligned with xino/fsid assumptions elsewhere. `nr` includes data-only layers while `nr_data` is a suffix count, so users must preserve the ordering invariant. Temporary path and name ownership must be clear to avoid leaks during parse failure or mount success.

## Test/Build Signals
Build success verifies all users agree on the context layout. Runtime tests should exercise max-layer rejection, lower/data suffix handling, explicit option conflict tracking, and cleanup after failed mount parsing.
