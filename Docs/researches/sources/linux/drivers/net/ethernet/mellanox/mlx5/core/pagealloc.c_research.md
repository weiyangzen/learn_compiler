# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/pagealloc.c

## Purpose
This file manages firmware-owned adapter pages for mlx5 devices. It answers firmware page requests, gives 4 KiB adapter pages backed by host pages, reclaims pages during teardown, tracks ownership per function, and exposes lifecycle hooks used by device startup, shutdown, and EQ page-request events.

## Important APIs/Data Structures
The external entry points are `mlx5_satisfy_startup_pages()`, `mlx5_reclaim_startup_pages()`, `mlx5_pagealloc_init()`, `mlx5_pagealloc_cleanup()`, `mlx5_pagealloc_start()`, `mlx5_pagealloc_stop()`, and `mlx5_wait_for_pages()`. `struct fw_page` tracks a DMA-mapped system page, the firmware base address, owning function, free 4 KiB subpage bitmask, rb-tree node, and free-list node. `struct mlx5_pages_req` carries asynchronous EQ page requests to a workqueue. `dev->priv.page_root_xa` maps encoded function IDs to rb-tree roots, while `dev->priv.free_list`, `fw_pages`, and `page_counters[]` provide global and per-function accounting.

## Control Flow
Startup queries firmware with `QUERY_PAGES`; if pages are requested, `give_pages()` allocates or reuses tracked 4 KiB chunks, builds a `MANAGE_PAGES` give command, and updates counters on success. Runtime page-request EQs enter `req_pages_handler()`, are copied into `mlx5_pages_req`, and run in `pages_work_handler()`, which chooses give, reclaim, or release-all behavior. Reclaim builds `MANAGE_PAGES` take commands, frees returned chunks through `free_4k()`, and updates counters. Full shutdown iterates every xarray rb-tree root and repeatedly reclaims until empty or a timeout expires.

## Dependencies
The implementation depends on mlx5 command helpers (`mlx5_cmd_do`, `mlx5_cmd_exec_inout`, `mlx5_cmd_check`), EQ notifier registration, DMA mapping APIs, rbtrees, xarrays, workqueues, timeout helpers, and debugfs setup/cleanup for page counters.

## Integration Points
SR-IOV teardown waits on `page_counters[]` through `mlx5_wait_for_pages()`. Device bring-up calls startup page satisfaction before normal operation. Device shutdown calls reclaim before freeing the allocator. EQ page-request events are delivered through `mlx5_eq_notifier_register()`.

## Risks
The allocator has strict accounting coupling between firmware responses, rb-tree entries, free-list membership, and per-function counters. Incorrect function encoding, missed release-all events, or reclaim timeouts can leak DMA pages or leave counters nonzero. The address-zero remap path and partial failure unwind in `give_pages()` are sensitive because each page reported to firmware must be freed exactly once if the command fails.

## Test/Build Signals
Build coverage requires mlx5 core with page allocation enabled. Runtime signals include warning logs for duplicate or missing pages, nonzero `fw_pages` after reclaim, `give_pages_dropped`, `reclaim_pages_discard`, and timeout warnings from `mlx5_wait_for_pages()`. Exercising PF, VF, ECPF, EC VF, and SF page requests is important because function-type accounting differs.
