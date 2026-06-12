# Research: sources/linux/drivers/scsi/snic/snic_res.h

## Purpose
This header provides inline helpers for constructing firmware requests and posting them through vNIC work queues. It also declares resource management functions implemented in `snic_res.c`.

## Important APIs/Data Structures
`snic_icmnd_init()` fills a `struct snic_host_req` for SCSI I/O, including target, LUN, CDB, data length, SG list address, and sense buffer. `snic_itmf_init()` fills a task-management request. `snic_queue_wq_eth_desc()` writes an Ethernet-style work-queue descriptor and posts it with `svnic_wq_post()`.

## Control Flow
Higher-level code allocates and fills a `snic_host_req`, calls one of the initializers, then queues the request through `snic_queue_wq_desc()`, which ultimately calls `snic_queue_wq_eth_desc()`. Resource setup code calls the declared `snic_get_vnic_config()`, `snic_get_res_counts()`, and `snic_alloc_vnic_res()` functions before queues are enabled.

## Dependencies
The header depends on firmware interface definitions, work-queue descriptor encoding, vNIC queue helpers, and completion-queue firmware service definitions. Several included headers are outside this work item but are part of the same driver build.

## Integration Points
`snic_scsi.c` uses the I/O and task-management initializers for queuecommand, abort, and LUN reset. `snic_disc.c` uses lower-level request/header helpers for report-target requests. `snic_io.c` uses `snic_queue_wq_eth_desc()` during DMA posting.

## Risks
The inline functions perform direct `memcpy()` of LUN and CDB data; callers must enforce `cdb_len <= SNIC_CDB_LEN` and valid LUN buffers. `snic_queue_wq_eth_desc()` assumes the work-queue descriptor type and DMA address target bits match firmware expectations.

## Test/Build Signals
Build coverage checks inline dependencies. Runtime signals include valid firmware decoding of I/O and ITMF requests, correct work-queue posted/fetch index behavior, and no firmware SGL or invalid-parameter status during I/O.
