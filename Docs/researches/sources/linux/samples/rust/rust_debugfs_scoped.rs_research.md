# Research: sources/linux/samples/rust/rust_debugfs_scoped.rs

## Purpose
Demonstrate scoped debugfs lifetimes where dynamically created files and directories are cleaned up by owning `Scope` objects.

## Important APIs/Data Structures
Uses `debugfs::Dir`, `debugfs::Scope`, `write_only_callback_file`, `KVec`, `KBox`, `Atomic<usize>`, and `Mutex<[u8; SZ_4K]>`. `ModuleData` tracks dynamic device scopes; `DeviceData` stores a name, numeric files, and a blob.

## Control Flow
Module init creates `rust_scoped_debugfs`, a `dynamic` subdir, and a `control` scope. Writing to `control/create` parses a name and numbers, creates a scoped dynamic directory with numeric files and a blob, and stores its scope. Writing to `control/remove` removes scopes by name.

## Dependencies
Requires Rust and `DEBUG_FS`.

## Integration Points
Integrates debugfs callbacks, user-slice parsing, scoped cleanup, and kernel allocation containers.

## Risks
Names and input are limited to 128 bytes. Removal uses exact byte comparison after trimming input.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DEBUGFS_SCOPED`; runtime signal is creation/removal of directories under `rust_scoped_debugfs/dynamic`.
