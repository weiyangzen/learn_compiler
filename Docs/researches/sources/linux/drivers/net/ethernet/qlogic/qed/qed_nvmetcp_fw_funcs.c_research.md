# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.c

## Purpose
`qed_nvmetcp_fw_funcs.c` builds NVMe/TCP firmware task contexts and SQEs for host read, host write, initial connection request, and task cleanup operations. It converts NVMe/TCP and storage SGL inputs into the E5 NVMeTCP context layout consumed by firmware.

## Important APIs/Data Structures
- `init_nvmetcp_host_read_task()`, `init_nvmetcp_host_write_task()`, `init_nvmetcp_init_conn_req_task()`, and `init_cleanup_task_nvmetcp()` are the externally used helpers.
- `init_scsi_sgl_context()` fills firmware SGL parameter and cached SGE descriptors from `struct storage_sgl_task_params`.
- `nvmetcp_is_slow_sgl()` classifies SGLs as slow when they exceed the firmware fast SGE threshold and have a small middle SGE.
- `init_default_nvmetcp_task()` clears and initializes `struct e5_nvmetcp_task_context`, copies PDU/NVMe command headers with word swapping, and sets common M/U/Y-storm fields.
- `init_sqe()` fills `struct nvmetcp_wqe` fields when the caller provided an SQE pointer.

## Control Flow
Read and write helpers call a common RW initializer, which initializes default task context, places TX SGLs into Y-storm context or RX SGLs into M-storm context, computes slow/fast SGE count, sets U-storm receive/ack expectations, and creates the SQE. Initial connection request initialization uses the non-I/O header path, configures optional TX and RX SGL contexts, sets remaining RX task size, and emits a middle-path SQE. Cleanup only emits a cleanup SQE and does not initialize a full task context.

## Dependencies
The file depends on firmware HSI layouts from `common_hsi.h`, `storage_common.h`, `nvmetcp_common.h`, and public NVMeTCP interface definitions. It also relies on Linux byteorder helpers and firmware bitfield macros such as `SET_FIELD()`.

## Integration Points
The functions are assigned into `qed_nvmetcp_ops_pass` in `qed_nvmetcp.c`, allowing the upper NVMe/TCP offload client to initialize task memory before ringing firmware queues. The context fields align with E5 storm contexts and NVMe/TCP WQE definitions used by firmware.

## Risks
The header copy path casts PDU and NVMe command pointers to `u32 *` and byte-swaps fixed ranges, so alignment and structure size assumptions are critical. Slow SGL classification controls firmware fast/slow paths; incorrect `num_sges` or `small_mid_sge` inputs can produce invalid WQE SGE counts. `init_cleanup_task_nvmetcp()` passes a null SGL pointer to `init_sqe()`, which is safe only because the cleanup case does not dereference it before returning.

## Test/Build Signals
Unit-level validation should inspect generated contexts and SQEs for read, write with and without in-capsule data, slow SGL, login request with TX/RX buffers, and cleanup. Build coverage requires `CONFIG_QED_NVMETCP` and the storage/NVMeTCP firmware HSI headers.
