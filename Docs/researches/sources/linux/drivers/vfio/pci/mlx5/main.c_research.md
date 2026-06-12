# Research: sources/linux/drivers/vfio/pci/mlx5/main.c

## Purpose
This file is the VFIO PCI front end for mlx5 virtual functions with live migration support. It exposes migration files to userspace, implements the VFIO migration state machine, handles pre-copy ioctls, and registers the PCI driver.

## Important APIs/Data Structures
- `mlx5vf_save_fops` and `mlx5vf_resume_fops` back anon-inode migration files.
- `mlx5vf_pci_mig_ops` provides `migration_set_state`, `migration_get_state`, and `migration_get_data_size`.
- `mlx5vf_pci_log_ops` connects VFIO dirty logging to the page tracker in `cmd.c`.
- `mlx5vf_pci_ops` wraps generic `vfio_pci_core_*` operations with mlx5-specific open, close, init, and release hooks.
- Migration buffers come from `cmd.c` and are sequenced through `buf_list`, `avail_list`, file positions, and optional stop-copy chunks.

## Control Flow
On probe the driver allocates an `mlx5vf_pci_core_device`, stores it as drvdata, and registers it with VFIO PCI core. Device init calls `mlx5vf_cmd_set_migratable()` to enable migration if hardware capabilities pass. Open enables the generic VFIO PCI device and starts in `RUNNING`.

`mlx5vf_pci_set_device_state()` loops through `vfio_mig_get_next_state()` arcs and delegates each step to `mlx5vf_pci_step_device_state_locked()`. P2P arcs issue suspend/resume commands. Stop-copy creates a save file, saves device data, and returns the file. Resume creates a write-only file and later loads parsed image records. Pre-copy creates an initial save file, supports `VFIO_DEVICE_FEATURE_MIG_PRECOPY_INFO`, and may schedule incremental saves. Reset completion defers cleanup if the state mutex is already held.

## Dependencies
The file depends on VFIO PCI core operations, anon-inode file APIs, copy-to/from-user, polling, mutex/spinlock/completion synchronization, and all MLX5 command helpers declared in `cmd.h`.

## Integration Points
It is selected by the mlx5 VFIO PCI module and matches Mellanox ConnectX VF override IDs. It exports migration and dirty-log behavior through VFIO core, and relies on `cmd.c` for firmware commands, data-buffer DMA, and page tracking.

## Risks
Migration file lifetime is delicate because files are returned to userspace while driver state may be reset or detached. Pre-copy cleanup, async save completion, and deferred reset must preserve lock ordering. The resume parser treats the migration stream as structured records, so malformed or oversized records must continue to fail safely.

## Test/Build Signals
Build signals include successful module compile with `IOMMUFD` namespace import and mlx5 migration symbols. Runtime signals include probe on supported VF IDs, successful pre-copy/stop-copy/resume transitions, working poll/read/write on migration files, reset recovery without deadlocks, and dirty logging through VFIO log ops.
