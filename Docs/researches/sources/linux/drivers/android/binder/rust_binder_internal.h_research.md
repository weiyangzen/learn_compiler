# Research: sources/linux/drivers/android/binder/rust_binder_internal.h

## Purpose
This header defines C-side internal binderfs-facing types and Rust Binder exports that are not part of the public UAPI. It is mainly the contract between `rust_binderfs.c` and the Rust Binder module.

## Important APIs/Data Structures
- `RUST_BINDERFS_SUPER_MAGIC`: filesystem magic used by binderfs mounts.
- Opaque `rust_binder_context`.
- `struct binder_device`: inode-private data for binderfs device nodes; owns a minor and a Rust context reference.
- Binder log export declarations: `rust_binder_stats_show`, `rust_binder_state_show`, `rust_binder_transactions_show`, `rust_binder_proc_show`.
- `extern const struct file_operations rust_binder_fops`.
- Context lifecycle exports: `rust_binder_new_context`, `rust_binder_remove_context`.
- `struct binderfs_mount_opts` and `struct binderfs_info`: binderfs mount state shared across the C implementation.

## Control Flow
This file is declarative only. The main runtime pattern is that binderfs stores `binder_device` in `inode->i_private`, uses `rust_binder_fops` for normal Rust-backed binder devices, and uses the exported show callbacks for debug files under `binder_logs`.

## Dependencies
- Includes Linux seq_file and Binder UAPI headers.
- Consumed by `rust_binderfs.c`.
- Its declarations are implemented in `rust_binder_main.rs`.

## Integration Points
- Anchors mount-time filesystem identity and per-device context ownership.
- Supplies the common data model used when binderfs creates binder devices, control devices, and debug files.

## Risks
- `binder_device.ctx` ownership rules matter: normal devices own a Rust context reference, binder-control uses `NULL`, and teardown paths must treat both correctly.
- Because this header is not bindgen input, it can drift from Rust implementation details unless maintained carefully alongside `rust_binder_main.rs`.

## Test/Build Signals
- Build signals are straightforward C/Rust linkage of exported functions and structs.
- Runtime validation includes successful binderfs mount, device creation/removal, and opening debug files backed by Rust show callbacks.
