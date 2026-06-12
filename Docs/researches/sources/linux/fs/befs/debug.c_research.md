# Research: sources/linux/fs/befs/debug.c

## Purpose
This file centralizes BeFS error, warning, debug, and structural dump logging.

## Important APIs/Data Structures
Public functions are `befs_error`, `befs_warning`, `befs_debug`, `befs_dump_inode`, `befs_dump_super_block`, `befs_dump_index_entry`, and `befs_dump_index_node`. It formats messages with `pr_err`, `pr_warn`, or `pr_debug` and includes the superblock id.

## Control Flow
Error and warning functions always format and emit messages. `befs_debug` and dump functions emit only under `CONFIG_BEFS_DEBUG`; otherwise their bodies compile to no runtime output. Dump helpers convert disk-endian fields before printing.

## Dependencies
It depends on BeFS shared types, endian conversion helpers, Linux printk APIs, varargs formatting, and optional `CONFIG_BEFS_DEBUG`.

## Integration Points
All BeFS implementation files call these helpers for diagnostics. `btree.c`, `inode.c`, and `super.c` call dump helpers while parsing disk buffers.

## Risks
Debug dumps read many fields from disk-backed structures, so they should be used only after buffers are valid enough to inspect. Logging must not become noisy unless debug is intentionally enabled. Format specifier mismatches are a risk with 64-bit on-disk values.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_BEFS_DEBUG`. Runtime signals include errors tagged with `sb->s_id` and debug mount/configuration producing detailed inode, superblock, and B+tree output.
