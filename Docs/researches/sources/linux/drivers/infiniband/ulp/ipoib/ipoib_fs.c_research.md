# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib_fs.c

## Purpose
`ipoib_fs.c` implements IPOIB debugfs support. It creates a global `ipoib` debugfs directory and per-interface files that show multicast group and path-cache state through seq_file iterators supplied by the main and multicast files.

## Important APIs and Data Structures
The file exposes `ipoib_register_debugfs()`, `ipoib_unregister_debugfs()`, `ipoib_create_debug_files()`, and `ipoib_delete_debug_files()`. It defines seq operations for multicast groups (`ipoib_mcg_sops`) and path records (`ipoib_path_sops`). `format_gid()` renders `union ib_gid` as colon-separated 16-bit fields. The seq callbacks use `struct ipoib_mcast_iter` and `struct ipoib_path_iter`, which are opaque here and implemented under `CONFIG_INFINIBAND_IPOIB_DEBUG` in other IPOIB files.

## Control Flow
Module/debug registration creates `/sys/kernel/debug/ipoib`. When a matching netdevice is registered or renamed, per-device files named `<ifname>_mcg` and `<ifname>_path` are created. Opening the files drives seq iteration: `start` allocates an iterator and advances to the requested position, `next` advances one record, `show` prints the current multicast or path information, and `stop` is a no-op. Device removal deletes the dentries.

## Dependencies
The file depends on Linux debugfs, seq_file, and slab APIs plus IPOIB iterator functions declared in `ipoib.h`. Path display depends on SA path helpers such as `sa_path_get_dlid()` and `ib_rate_to_mbps()`.

## Integration Points
`ipoib_main.c` registers a netdevice notifier under debug builds that calls create/delete file helpers on register, changename, and unregister. `ipoib_multicast.c` supplies multicast iteration state. `ipoib_main.c` supplies path iteration state. The per-file private pointer is the netdevice.

## Risks
Iterator lifetime is split between this file and providers. The current `stop` does not free the iterator, while `start` and `next` free only on exhaustion; this makes leak behavior worth checking against the generated `DEFINE_SEQ_ATTRIBUTE` open/release flow and local iterator ownership conventions. Debugfs output races are mitigated by provider-side locking, but the file uses copied snapshots and can show transient state.

## Test and Build Signals
This file is active only with `CONFIG_INFINIBAND_IPOIB_DEBUG`. Build should verify debug and non-debug configurations because `ipoib.h` provides stubs otherwise. Runtime signals are creation/removal of `/sys/kernel/debug/ipoib/<ifname>_mcg` and `<ifname>_path`, readable output after multicast joins and path resolution, and correct rename cleanup/recreation.
