# Research: sources/linux/include/linux/tracefs.h

## Purpose
This header declares helpers for creating and removing tracefs and eventfs directories and files used by tracing infrastructure.

## Important APIs/data structures
- `struct eventfs_file` and `struct eventfs_entry` describe lazily created eventfs entries, callbacks, names, modes, and private data.
- Eventfs APIs include `eventfs_create_events_dir()`, `eventfs_create_dir()`, `eventfs_create_file()`, `eventfs_remove_events_dir()`, and `eventfs_remove_dir()`.
- Tracefs APIs include `tracefs_create_file()`, `tracefs_create_dir()`, `tracefs_create_instance_dir()`, `tracefs_remove()`, and `tracefs_initialized()`.

## Control flow
Tracing code creates directories and files under tracefs or eventfs, supplying file operations and private data. On teardown it removes the dentry or eventfs inode tree. Instance directories can use a caller-provided `rmdir` callback to control removal.

## Dependencies
The header includes filesystem, seq_file, and type definitions. It depends on tracefs/eventfs implementations for actual inode and dentry management.

## Integration points
It integrates trace arrays, event files, tracing instances, dynamic event controls, and user-visible tracefs file operations.

## Risks
Tracefs lifetime is tied to dentries and private data owned by tracing subsystems. Lazy eventfs creation means callbacks must tolerate delayed lookup and removal races. Permissions and modes affect user access to tracing controls.

## Test/build signals
Signals include tracefs mounting, event directory creation, file creation with expected modes, instance directory removal, and clean teardown without dangling private data.
