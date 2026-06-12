# Research: sources/linux/kernel/liveupdate/kexec_handover_debugfs.c

## Purpose
`kexec_handover_debugfs.c` exposes KHO state through debugfs. It publishes incoming and outgoing FDT blobs, registered subtree blobs, and scratch region address and size files under `/sys/kernel/debug/kho`.

## Important APIs and Data Structures
The local `struct fdt_debugfs` tracks each debugfs blob wrapper, file dentry, and list node. Internal APIs are `kho_debugfs_init()`, `kho_in_debugfs_init()`, `kho_out_debugfs_init()`, `kho_debugfs_blob_add()`, and `kho_debugfs_blob_remove()`.

## Control Flow
Initialization creates the root `kho` directory. Outgoing setup creates `out`, `out/sub_fdts`, `scratch_phys`, and `scratch_len`. Incoming setup creates `in`, `in/sub_fdts`, adds the root FDT, scans FDT child nodes for subtree physical addresses and sizes, and adds each subtree as a binary blob.

## Dependencies
The file depends on debugfs, seq_file show helpers, libfdt, KHO ABI property names, and KHO scratch globals.

## Integration Points
`kexec_handover.c` initializes these debugfs trees during KHO setup and updates subtree blobs when `kho_add_subtree()` or `kho_remove_subtree()` modifies outgoing FDT content.

## Risks
Debugfs creation failures are non-fatal for incoming state but can reduce observability. Blob wrappers reference live preserved memory, so removal must track by blob pointer and delete entries before freeing preserved subtrees.

## Test/Build Signals
Build requires `CONFIG_KEXEC_HANDOVER_DEBUGFS`. Runtime checks include presence of `/sys/kernel/debug/kho/out/fdt`, `out/sub_fdts/*`, optional `in/fdt`, scratch files, and correct blob sizes matching `fdt_totalsize()` or subtree properties.
