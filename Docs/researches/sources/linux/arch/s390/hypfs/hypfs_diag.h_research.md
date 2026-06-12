# Research: sources/linux/arch/s390/hypfs/hypfs_diag.h

## Purpose
This header defines the internal DIAG 204 support interface used by the hypfs implementation. It gives callers a format query, buffer acquisition, store operation, and optional filesystem-layer lifecycle hooks behind a small configuration-aware wrapper surface.

## Important APIs/Data Structures
Its key declarations are diag204_get_info_type, diag204_get_buffer, diag204_store, __hypfs_diag_fs_init, and __hypfs_diag_fs_exit. The static inline wrappers hypfs_diag_fs_init and hypfs_diag_fs_exit turn CONFIG_S390_HYPFS_FS into a simple no-op or delegated call.

## Control Flow
There is no runtime logic beyond the inline configuration wrappers. Those wrappers centralize the decision about whether the optional filesystem layer should be invoked.

## Dependencies
It depends on asm/diag.h for enum diag204_format and on the implementation in hypfs_diag.c plus the optional filesystem support file outside the listed subset.

## Integration Points
hypfs_diag.c includes this header for its own declarations and to invoke optional filesystem setup or teardown. The wrappers also hide CONFIG_S390_HYPFS_FS details from callers elsewhere in hypfs.

## Risks
The main risk is interface drift between this declaration file and the implementation files, especially because some functions are always present while others are config-gated. Misunderstanding the wrapper behavior could also make callers assume filesystem support exists when it does not.

## Test/Build Signals
Compile success with and without CONFIG_S390_HYPFS_FS is the primary validation signal. Runtime confirmation comes from optional filesystem initialization happening only when enabled while the base DIAG 204 support continues to work either way.
