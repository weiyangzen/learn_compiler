# Research: sources/linux/fs/overlayfs/params.c

## Purpose
`params.c` implements overlayfs mount option parsing, fs_context lifecycle, default option selection from module parameters/config, lower/data/upper/work path parsing, option dependency verification, reconfigure behavior, mount option display, and cleanup of partially initialized mount state.

## Important APIs/Data Structures
Important APIs include `ovl_init_fs_context()`, `ovl_free_fs()`, `ovl_fs_params_verify()`, `ovl_show_options()`, `ovl_xino_mode()`, and the `ovl_parameter_spec[]` table. Local helpers parse escaped comma and colon separators, resolve directory paths, add or reset layers, handle file-descriptor based path options, and validate upper/lower constraints. `struct ovl_fs_context` and `struct ovl_opt_set` from `params.h` track parsed layers and explicitly requested options.

## Control Flow
`ovl_init_fs_context()` allocates `ovl_fs_context` and `ovl_fs`, installs default config values, and sets `fc->ops`. `ovl_parse_param()` rejects new-api reconfigure changes, parses options with `fs_parse()`, and dispatches lowerdir, lowerdir+, datadir+, upperdir, workdir, feature flags, `volatile`, `userxattr`, and `override_creds`. Legacy `lowerdir=` is split by `:` and `::`, while new additive options append individually. `ovl_fs_params_verify()` then normalizes or rejects conflicting options before `super.c` builds the mount.

## Dependencies
This file depends on VFS fs_context/fs_parser APIs, kernel path lookup, xattr-related capabilities, overlayfs feature enums and config structures, and superblock fill/free functions. It relies on `ovl_dentry_weird()` and `ovl_dentry_casefolded()` to reject unsupported layer roots early.

## Integration Points
`super.c` calls `ovl_fs_params_verify()` and consumes `ctx->upper`, `ctx->work`, and `ctx->lower`. `ovl_fs_type` exposes `ovl_parameter_spec`. `/proc/mounts` and mountinfo use `ovl_show_options()`. `ovl_free()` and `ovl_free_fs()` are the failure-path glue between fs_context parsing and superblock ownership transfer.

## Risks
Layer ordering is strict: data-only lowers cannot precede regular lowers, and legacy `lowerdir=` cannot be mixed with new append options. Feature dependencies are easy to regress: metacopy needs redirect support, NFS export needs index and conflicts with metacopy/verity, userxattr constrains redirect/metacopy, and trusted xattr features require privilege unless `userxattr` is used. Escaping and relative path compatibility are user-visible mount ABI.

## Test/Build Signals
Tests should cover legacy and new mount APIs, escaped commas/colons, `lowerdir=` replacement, lowerdir+/datadir+ ordering, readonly/non-upper mounts, `override_creds`, reconfigure rejection, userxattr privilege behavior, and mount option rendering. Build signals include compilation with module parameter defaults toggled by overlayfs Kconfig options.
