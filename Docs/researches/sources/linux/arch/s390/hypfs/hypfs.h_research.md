# Research: sources/linux/arch/s390/hypfs/hypfs.h

## Purpose
This header is the shared internal interface for the s390 hypfs implementation. It declares the initialization and file-creation hooks for the different hypervisor back ends and defines the debugfs adapter data structures used by hypfs_dbfs.c.

## Important APIs/Data Structures
Important declarations include hypfs_diag_init or exit or create_files, the parallel VM hooks, diag0c and SPRP lifecycle hooks, and hypfs_fs_init with its CONFIG_S390_HYPFS_FS gate. The key local data structures are hypfs_dbfs_data, which represents a transient generated file payload, and hypfs_dbfs_file, which describes one debugfs file with callbacks for data_create, data_free, optional ioctl handling, and private lock or dentry state.

## Control Flow
The only logic in the header is the static inline gating wrappers around hypfs_fs_init. They turn CONFIG_S390_HYPFS_FS into a runtime no-op return when the filesystem layer is disabled.

## Dependencies
It depends on VFS, debugfs, workqueue, kref, and asm/hypfs types. It also assumes the implementation files fill in the declared callbacks and lifecycle functions consistently.

## Integration Points
hypfs_dbfs.c consumes hypfs_dbfs_file definitions to create debugfs files, and hypfs_diag.c uses the lifecycle declarations and fs-init wrappers declared here. Other unlisted hypfs back ends also plug into the same header contract.

## Risks
This header is a coordination point between several subsystems, so callback signature drift or inconsistent lifetime expectations can break debugfs behavior. Because CONFIG_S390_HYPFS_FS changes behavior through inline wrappers, reviewers must consider both enabled and disabled cases.

## Test/Build Signals
Compile success across hypfs_dbfs.c and hypfs_diag.c is the first signal. Runtime validation comes from successful debugfs file creation, init sequencing, and optional filesystem initialization when CONFIG_S390_HYPFS_FS is enabled.
