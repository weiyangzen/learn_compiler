# Research: sources/linux/drivers/scsi/mpi3mr/mpi/mpi30_tool.h

## Purpose
Defines MPI 3.0 tool/diagnostic-buffer request structures and constants used by mpi3mr to post and manage host diagnostic buffers such as trace and firmware diagnostic buffers.

## Important APIs/Data Structures
Constants define diagnostic buffer types `MPI3_DIAG_BUFFER_TYPE_TRACE` and `MPI3_DIAG_BUFFER_TYPE_FW`, manage actions release/pause/resume/clear, and the segmented post message flag. `struct mpi3_diag_buffer_post_request` contains common MPI request fields, change count, buffer type, DMA address, and length. `struct mpi3_diag_buffer_manage_request` contains common MPI request fields, change count, buffer type, and management action.

## Control Flow
There is no executable flow in the header. In the driver flow, a diagnostic buffer is allocated, a post request is filled with type, DMA address, length, and optionally the segmented flag, then submitted through the admin queue. Later a manage request is submitted with the release, pause, resume, or clear action to change controller ownership or state of that buffer.

## Dependencies
Depends on kernel endian/fixed-width types and common MPI function codes from the transport header. It is included by `mpi3mr.h`, where host diagnostic buffer descriptors and posting/release helper prototypes are declared.

## Integration Points
`mpi3mr_app.c` directly uses these definitions in `mpi3mr_issue_diag_buf_post` and `mpi3mr_issue_diag_buf_release`. The post helper sets `MPI3_FUNCTION_DIAG_BUFFER_POST`, `MPI3_DIAG_BUFFER_TYPE_*`, address, length, and `MPI3_DIAG_BUFFER_POST_MSGFLAGS_SEGMENTED` for segmented trace buffers. The release helper sets `MPI3_FUNCTION_DIAG_BUFFER_MANAGE` and `MPI3_DIAG_BUFFER_ACTION_RELEASE`.

## Risks
Diagnostic buffers are shared with firmware through DMA, so wrong address, length, type, or segmented flag handling can corrupt capture data or cause firmware command failures. The manage action is stateful; releasing a buffer that is not posted or failing to update local status consistently can leave user-space HDB upload/repost behavior out of sync with firmware.

## Test/Build Signals
Build with mpi3mr diagnostic-buffer support and verify admin command construction for trace and firmware buffers. Runtime signals include successful HDB allocation, post, release, status-change event handling, BSG query/upload/repost operations, and reset paths that skip or re-post buffers according to local `diag_buffer_desc` state.
