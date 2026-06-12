# Research: sources/linux/security/apparmor/include/apparmorfs.h

## Purpose
This header defines the AppArmor securityfs/apparmorfs interface used to expose policy namespaces, profiles, raw policy data, and feature/status files to userspace. It is a declaration boundary between policy/profile objects and the filesystem code that creates dentries for them.

## Important APIs/data structures
`struct aa_sfs_entry` is the generic securityfs entry descriptor, carrying a name, dentry, mode, value type, value union, and file operations. `enum aa_sfs_type` distinguishes booleans, strings, u64 values, custom file operations, and directories. The `AA_SFS_FILE_*` and `AA_SFS_DIR` macros construct static entries. `enum aafs_ns_type` and `enum aafs_prof_type` define stable indexes into namespace/profile dentry arrays, with helpers such as `ns_subload()` and `prof_dir()`.

## Control flow
The header itself has no executable control flow, but it shapes AppArmor filesystem lifecycle flow: `aa_create_aafs()` creates the global filesystem view, namespace/profile mkdir helpers create per-object dentries, migration/removal helpers update those dentries when policy objects are replaced or removed, and `aa_destroy_aafs()` tears the interface down.

## Dependencies
It depends on kernel VFS/securityfs types such as `struct path`, `struct dentry`, `umode_t`, and `struct file_operations`, and forward-declares `aa_profile`, `aa_ns`, and `aa_loaddata` to avoid pulling in the full policy graph.

## Integration points
Namespace objects in `policy_ns.h` and profile objects in `policy.h` embed dentry arrays indexed by these enums. Raw-data export is gated by `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`; callers can use `__aa_fs_create_rawdata()` and `__aa_fs_remove_rawdata()` unconditionally because the header provides no-op stubs when export is disabled.

## Risks
The enum indexes are an ABI-like internal contract with dentry arrays, so inserting or reordering values without updating object layouts can misaddress dentries. Conditional raw-data stubs can hide missing export behavior in builds where the config is off. The value union in `aa_sfs_entry` requires correct `v_type` pairing.

## Test/build signals
Build coverage comes from compiling AppArmor with and without `CONFIG_SECURITY_APPARMOR_EXPORT_BINARY`. Runtime signals are successful apparmorfs creation, namespace/profile directory creation and removal, raw policy data visibility in export-enabled builds, and clean teardown through `aa_destroy_aafs()`.
