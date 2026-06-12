# Research: sources/linux/fs/efivarfs/file.c

## Purpose
This file implements regular-file operations for efivarfs variables. Each file represents one EFI variable, with the first four bytes of file content containing EFI attributes followed by variable data.

## Important APIs/Data Structures
The exported `efivarfs_file_operations` provides `.open`, `.read`, `.write`, and `.release`. It works with `struct efivar_entry`, `struct efi_variable`, inode size, `open_count`, and the `removed` flag.

## Control Flow
Open stores the `efivar_entry` in `file->private_data` and increments the open count under the inode lock. Read rate-limits the caller, asks firmware for the variable size, treats `-ENOENT` as EOF for uncommitted files, allocates an attributes-plus-data buffer, retrieves the variable, prefixes attributes, and serves the buffer through `simple_read_from_buffer`. Write validates that attributes are present and within `EFI_VARIABLE_MASK`, copies payload data, locks the inode, rejects writes to removed entries, calls `efivar_entry_set_get_size`, and updates inode size and timestamps when firmware accepts the set. Release decrements open count and removes zero-length deleted variables from the dcache tree.

## Dependencies
The code depends on EFI variable access wrappers in `vars.c`, VFS inode locking, usercopy helpers, ratelimit state on user credentials, and simple filesystem removal helpers.

## Integration Points
These operations are assigned by `efivarfs_get_inode` for regular variable files. Write and release coordinate with create/unlink flows in `inode.c` and with firmware state resync in `super.c`.

## Risks
Firmware variable writes are security-sensitive and can delete variables when size becomes zero. Races with unlink or failed create are guarded by `removed`, but correct inode locking is required. Reads can be delayed by per-user rate limiting, which may affect callers expecting low-latency firmware access.

## Test/Build Signals
Tests should cover reading existing variables, reading uncommitted zero-length entries as EOF, rejecting invalid attributes, variable creation followed by write, deletion by write, unlink races, and release-triggered dentry removal.
