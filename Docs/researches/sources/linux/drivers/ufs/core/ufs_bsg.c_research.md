# Research: sources/linux/drivers/ufs/core/ufs_bsg.c

## Purpose
`ufs_bsg.c` exposes a UFS BSG endpoint that lets userspace submit raw UPIU, UIC, query, task-management, and advanced RPMB commands through the block SCSI generic infrastructure.

## Important APIs/Data Structures
- Public lifecycle APIs: `ufs_bsg_probe()` and `ufs_bsg_remove()`.
- Request/reply structures: `struct ufs_bsg_request`, `struct ufs_bsg_reply`, `struct ufs_rpmb_request`, and `struct ufs_rpmb_reply`.
- Main dispatch function: `ufs_bsg_request(struct bsg_job *job)`.
- Helper paths allocate descriptor buffers for query descriptors and DMA-map payload scatterlists for advanced RPMB requests.

## Control Flow
- Probe initializes `hba->bsg_dev`, names it `ufs-bsg<host_no>`, adds the device, and attaches a BSG queue with `ufs_bsg_request()` as handler.
- Request handling runtime-resumes the UFS device, dispatches by UPIU transaction code, copies descriptors to/from scatterlists as needed, sends raw UPIU or UIC commands through UFS core helpers, and completes successful BSG jobs.
- Advanced RPMB handling validates UFS version and advanced-RPMB enablement, validates EHS metadata, maps payload DMA according to request type, calls `ufshcd_advanced_rpmb_req_handler()`, and unmaps on exit.
- Remove tears down the BSG queue and device.

## Dependencies
Depends on `bsg-lib`, DMA mapping, SCSI host/device infrastructure, UFS UPIU definitions, UFS raw command helpers, and advanced RPMB support in the UFS core.

## Integration Points
The BSG node is an administrative/userspace passthrough interface for UFS controllers. It integrates with host probe before SCSI scan and with runtime PM to safely issue management commands.

## Risks
This is a privileged passthrough surface: descriptor sizes, scatterlist lengths, DMA directions, and message codes must be validated carefully. Error paths must avoid completing failed BSG jobs as successful and must always unmap DMA payloads.

## Test/Build Signals
Builds when `CONFIG_SCSI_UFS_BSG` is enabled. Runtime signals include creation of `ufs-bsgN`, successful NOP/query/UIC passthrough, descriptor read payload length reporting, and negative tests for invalid descriptor sizes and unsupported message codes.
