# Research: sources/linux/drivers/scsi/snic/snic_io.c

## Purpose
This file implements request allocation/freeing, work-queue descriptor posting, work-queue acknowledgement completion, untagged request cleanup, DMA unmapping, and descriptor/debug dumping for `snic`.

## Important APIs/Data Structures
Important functions are `snic_queue_wq_desc()`, `snic_wq_cmpl_handler()`, `snic_free_wq_buf()`, `snic_req_init()`, `snic_abort_req_init()`, `snic_dr_req_init()`, `snic_req_free()`, `snic_handle_untagged_req()`, `snic_release_untagged_req()`, `snic_free_all_untagged_reqs()`, and `snic_calc_io_process_time()`. Data structures include `struct snic_req_info`, `struct snic_host_req`, `struct snic_sg_desc`, vNIC WQ buffers, and generic CQ descriptors.

## Control Flow
Queueing maps the host request for DMA, checks WQ descriptor availability against active firmware requests, posts an Ethernet work-queue descriptor, and increments active firmware request counters. WQ completion services CQ entries, calls into `svnic_wq_service()`, and marks posted buffers acknowledged. Cleanup paths unmap DMA, remove untagged requests from `spl_cmd_list`, free response buffers, and return request objects to mempools.

## Dependencies
The file depends on vNIC work-queue and completion-queue helpers, PCI DMA APIs, mempools, firmware request formats, and `snic` locks/statistics. `snic_print_desc()` depends on firmware opcode names and request layout for diagnostics.

## Integration Points
All outbound firmware requests pass through this file. `snic_scsi.c` uses request allocation for SCSI I/O and task management; `snic_disc.c` and `snic_ctl.c` use untagged requests; `snic_main.c` drains WQ completions during cleanup.

## Risks
The source contains a duplicated function signature line for `snic_req_init()`, a direct compile risk. Work-queue capacity is based on global active firmware request count and assumes single-queue operation. Untagged cleanup holds `spl_cmd_lock` while freeing requests, so future changes should avoid introducing blocking operations under that lock.

## Test/Build Signals
Build should catch the duplicated signature if present. Runtime signals include no DMA mapping leaks, correct WQ ack handling, stable mempool allocation under pressure, descriptor-full backpressure returning `-ENOMEM`, and clean untagged request cleanup during remove.
