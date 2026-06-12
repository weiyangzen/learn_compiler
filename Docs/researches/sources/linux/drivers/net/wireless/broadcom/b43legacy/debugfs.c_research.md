# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/debugfs.c

## Purpose
`debugfs.c` implements b43legacy debugfs support. It creates per-device debug files for TSF access, ucode registers, shared memory dumps, TX status logs, manual restart, and dynamic debug flags.

## Important APIs and Data Structures
- `struct b43legacy_debugfs_fops` maps driver-specific read/write callbacks to one file entry and records whether `wl->irq_lock` is required.
- `b43legacy_debugfs_add_device()` allocates `struct b43legacy_dfsentry`, creates the per-wiphy directory, and registers debugfs files.
- `b43legacy_debugfs_remove_device()` tears down entries and frees TX status log storage.
- `b43legacy_debugfs_log_txstat()` appends `struct b43legacy_txstatus` records to a ring log.
- File callbacks include TSF read/write, ucode-register dump, SHM dump, TX status text dump, and restart trigger.

## Control Flow
Debugfs read calls lock `wl->mutex`, reject uninitialized devices, allocate a 16 KiB buffer on first read, optionally take `wl->irq_lock`, invoke the file-specific read callback, and then stream buffered data through `simple_read_from_buffer()`. When the read reaches EOF, the buffer is freed. Writes similarly lock the mutex, copy at most one page from userspace, optionally take the IRQ lock, and invoke the file-specific write callback.

Device add allocates the entry and TX-status log, creates a directory named after the wiphy, registers files with auxiliary fops metadata, and exposes boolean dynamic-debug knobs. TX status logging requires IRQs disabled, takes the log spinlock, advances the circular index, and copies the status record.

## Dependencies
This file depends on Linux debugfs, fs, slab, mutex, PCI/net headers, and local b43legacy core, DMA, PIO, and xmit headers. It calls main-driver helpers such as `b43legacy_tsf_read()`, `b43legacy_tsf_write()`, `b43legacy_shm_read16()`, and `b43legacy_controller_restart()`.

## Integration Points
`main.c` calls global init/exit during module load/unload and device add/remove during SSB core attach/detach. TX status paths call `b43legacy_debugfs_log_txstat()`. Runtime debug decisions in DMA and periodic work use `b43legacy_debug()`.

## Risks
Debugfs operations touch live hardware and must respect device state and locking. SHM dumps are binary little-endian data and can be truncated by the fixed buffer. Restart writes can reset hardware from userspace. The TX status log assumes logging from IRQ-disabled context. Missing cleanup would leave allocated buffers or log storage behind.

## Test/Build Signals
With `CONFIG_B43LEGACY_DEBUG=y`, building should include `debugfs.o` and expose a `b43legacy` debugfs root. Runtime checks include readable `tsf`, `ucode_regs`, `shm`, and `txstat` files after device init, writable `restart`, functioning dynamic debug booleans, and clean removal without use-after-free warnings.
