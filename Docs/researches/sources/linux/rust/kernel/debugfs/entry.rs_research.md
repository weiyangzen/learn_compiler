# Research: sources/linux/rust/kernel/debugfs/entry.rs

## Purpose
`entry.rs` is the low-level owning wrapper around DebugFS dentries. It maps Rust lifetimes and ownership to `debugfs_create_dir`, `debugfs_create_file_full`, and `debugfs_remove`.

## Important APIs/data structures
- `Entry<'a>` stores a raw `*mut bindings::dentry`, an optional owning parent `Arc<Entry<'static>>`, and lifetime phantom data for borrowed parents.
- `Entry::dynamic_dir` creates directories with optional owned parent references.
- `Entry::dynamic_file` creates files whose private data pointer is guaranteed by the caller to outlive the entry.
- `Entry::dir` and `Entry::file` create borrowed-lifetime entries for scoped debugfs trees.
- `Entry::empty` is a safe placeholder for disabled or failed paths.

## Control flow
Directory and file creation convert `CStr` names, parent entries, data pointers, and `FileOps<T>` into C debugfs calls. Dynamic entries hold an `Arc` to the parent to keep parent dentries alive. Borrowed entries encode parent/data lifetime in `Entry<'a>`.

Dropping any `Entry` calls `debugfs_remove` on its pointer. The type invariant permits null and error pointers, matching debugfs removal behavior.

## Dependencies
- C bindings for `debugfs_create_dir`, `debugfs_create_file_full`, and `debugfs_remove`.
- `FileOps<T>` supplies file mode and `file_operations`.
- `Arc<Entry<'static>>` keeps dynamic parent directories alive.
- `CStr`/`CStrExt` provide null-terminated names.

## Integration points
- Used only by `debugfs.rs` when `CONFIG_DEBUG_FS` is enabled.
- `Dir` owns `Arc<Entry<'static>>` values for reusable directories.
- `Scope` and `ScopedDir` use `Entry` to build trees whose cleanup is tied to scope drop.

## Risks
- `dynamic_file` is unsafe because the caller must ensure backing data outlives the debugfs entry.
- File private data type and `FileOps<T>` must agree; otherwise C callbacks cast to the wrong type.
- Parent lifetime handling is split between owned `Arc` and borrowed lifetime paths; mixing them incorrectly would risk dangling parent pointers.

## Test/build signals
- Build with `CONFIG_DEBUG_FS=y` validates the binding calls and `file_operations` wiring.
- Runtime debugfs smoke tests should create nested directories/files, drop handles, and confirm recursive cleanup.
- Drop-path tests should cover null/error entries through allocation failure or disabled paths where feasible.
