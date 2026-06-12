# Research: sources/linux/drivers/vfio/pci/mlx5/cmd.c

## Purpose
This file is the MLX5 VFIO PCI command and page-tracking backend. It translates VFIO migration/logging operations into mlx5 firmware commands, owns DMA-backed migration buffers, and builds the CQ/QP/page-track machinery used to read and clear dirty pages.

## Important APIs/Data Structures
- Public entry points include `mlx5vf_cmd_suspend_vhca()`, `mlx5vf_cmd_resume_vhca()`, `mlx5vf_cmd_query_vhca_migration_state()`, `mlx5vf_cmd_save_vhca_state()`, `mlx5vf_cmd_load_vhca_state()`, PD allocation helpers, migration buffer allocation/reuse helpers, and logging hooks `mlx5vf_start_page_tracker()`, `mlx5vf_stop_page_tracker()`, `mlx5vf_tracker_read_and_clear()`.
- `mlx5_vhca_data_buffer` carries migration pages, DMA mappings, mkeys, length/start metadata, and chunk flags.
- `mlx5_vhca_page_tracker` owns tracker object id, PD, UAR, CQ, host/FW QPs, event state, and error flags.
- Internal CQ/QP helpers create RC QPs, post receive WQEs, parse CQEs, and insert dirty addresses into `struct iova_bitmap`.

## Control Flow
Migratability setup checks VF capability, obtains the target VHCA id, allocates a workqueue, registers SR-IOV notifications, and installs VFIO migration/log ops if device capabilities permit. Save flow allocates/mapps pages, creates an mkey, issues asynchronous `SAVE_VHCA_STATE`, appends a migration header, puts buffers on the readable list, and wakes pollers. Load flow lazily DMA maps the incoming buffer and issues `LOAD_VHCA_STATE`. Dirty logging creates a page-track object over VFIO IOVA ranges, connects host/FW RC QPs, receives page-track reports through CQ polling, and tears all resources down on stop or close.

## Dependencies
The file depends on mlx5 command, core mkey/PD, UAR, CQ, QP, EQ notifier, fragment-buffer, and capability APIs, plus VFIO helpers for IOVA range coalescing and dirty bitmap insertion. DMA mapping may use IOVA state or per-page mappings.

## Integration Points
`main.c` calls this layer from VFIO migration state transitions and open/close paths. Firmware event notification drives detach handling and tracker change/error completion. VFIO log ops call the page-tracker functions.

## Risks
The command layer is lock-sensitive: most public functions require `mvdev->state_mutex`, while async save completion and CQ callbacks cross workqueue/interrupt contexts. DMA/mkey cleanup must stay paired with buffer reuse. Page tracking depends on firmware capability limits and correct CQ/QP resource ordering; detach or reset paths can otherwise race active migration files.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_VFIO_PCI` and mlx5 core headers with migration/page-track definitions. Runtime signals are successful VFIO migration state transitions, readable save file progress, successful resume loads, dirty logging start/report/stop, and no WARNs from lockdep, CQ polling, DMA mapping, or mkey cleanup paths.
