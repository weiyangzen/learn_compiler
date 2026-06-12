# Research: sources/linux/drivers/vfio/pci/mlx5/cmd.h

## Purpose
This header defines the shared MLX5 VFIO migration contract between the VFIO-facing state machine in `main.c` and the firmware/dirty-tracking implementation in `cmd.c`.

## Important APIs/Data Structures
- `enum mlx5_vf_migf_state` models migration file states: error, pre-copy error, pre-copy, stop-copy chunk save, and complete.
- `enum mlx5_vf_load_state` models the resume parser: header, header data, image prep/read, and firmware load.
- `struct mlx5_vf_migration_header` is the stream record format, with mandatory FW data and optional stop-copy-size tags.
- `struct mlx5_vf_migration_file` stores anon-inode file state, stream positions, pre-copy accounting, stop-copy chunk buffers, async command data, wait queues, and buffer lists.
- `struct mlx5vf_pci_core_device` extends `vfio_pci_core_device` with MLX5 migration capability flags, locks, current VFIO state, active migration files, page tracker, workqueue, notifier, and `mlx5_core_dev`.

## Control Flow
The header exposes command functions for suspend/resume/query/save/load, migration-file resource management, state-lock unlock handling, file disablement, async save work setup, and VFIO dirty-log hooks. `main.c` uses these declarations to drive state transitions, while `cmd.c` implements the actual firmware and DMA behavior.

## Dependencies
It includes VFIO PCI core headers and mlx5 driver/vport/CQ/QP headers. It also embeds `struct dma_iova_state`, Linux page pointers, list heads, completions, wait queues, work structs, and mlx5 notifier/CQ/QP objects.

## Integration Points
The key integration surface is `mlx5vf_cmd_set_migratable()`, which installs VFIO migration and logging ops into the core VFIO device after capability checks. File-operation code in `main.c` depends on the migration header tags and buffer helper APIs declared here.

## Risks
Many structure fields are concurrency-sensitive and are protected by different locks (`state_mutex`, file `lock`, `list_lock`, completions). Changing field ownership or header tags affects the userspace migration stream ABI and resume parser compatibility.

## Test/Build Signals
Compile success verifies that mlx5 and VFIO type declarations match. Runtime signals include correct state transitions, pre-copy ioctl behavior, save/resume file parsing, and page-tracker logging using the declared callback hooks.
