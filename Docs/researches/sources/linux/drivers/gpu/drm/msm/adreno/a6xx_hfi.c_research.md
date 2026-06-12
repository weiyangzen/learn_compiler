# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_hfi.c

## Purpose
`a6xx_hfi.c` implements the host-firmware interface used by the A6xx-class GMU path. It initializes shared HFI queues, sends typed command messages to GMU firmware, waits for acknowledgements, and builds the frequency, bandwidth, ACD, IFPC, start, slumber, and A8xx performance-table messages needed during GPU power-up and runtime frequency changes.

## Important APIs/data structures
- Public entry points are `a6xx_hfi_init()`, `a6xx_hfi_start()`, `a6xx_hfi_stop()`, `a6xx_hfi_set_freq()`, and `a6xx_hfi_send_prep_slumber()`.
- `struct a6xx_gmu` owns the HFI backing BO, `queues[]`, debug buffer metadata, frequency tables, bandwidth votes, ACD table, firmware mode flags, and the cached `bw_table`.
- `struct a6xx_hfi_queue` wraps firmware-visible queue headers/data with a spinlock, sequence counter, and short history ring for crash analysis.
- Message structs and IDs come from `a6xx_hfi.h`; this file fills those packed ABI payloads and sends them with `a6xx_hfi_send_msg()`.
- Bandwidth builders cover generic BCM-command-table generation plus hard-coded tables for A618, A619, A640 family, A650, A660, A663, A690, 7c3, A730, A740 family, and the default A6xx path.

## Control flow
- `a6xx_hfi_init()` lays out the queue table in `gmu->hfi.virt`: a table header, three queue headers, then 4 KiB command/response/debug queue payloads. Queue IDs differ between legacy and non-legacy GMU firmware.
- `a6xx_hfi_send_msg()` stamps the first dword with sequence, message type, dword count, and message ID, writes the command queue, rings `REG_A6XX_GMU_HOST2GMU_INTR_SET`, then waits for a matching response.
- Queue writes use `CIRC_SPACE`, spin locking, optional 4-dword alignment padding for non-legacy firmware, `dma_mb()`, and `WRITE_ONCE()` before notifying the GMU. Reads mirror this with `READ_ONCE()`, message-size validation, optional alignment, `dma_mb()`, and read-index update.
- `a6xx_hfi_wait_for_ack()` waits for GMU2HOST message interrupts, drains unexpected error or unrelated response packets, validates `ret_header` sequence number, copies optional response payloads, and returns firmware error state as `-EINVAL`.
- Startup diverges by firmware generation: legacy start sends GMU init, firmware-version exchange, v1 perf table, bandwidth table, and a test marker; non-legacy start sends perf table, bandwidth table, optional ACD and IFPC enables, core firmware start, and start message.

## Dependencies
- Includes `a6xx_gmu.h`, `a6xx_gmu.xml.h`, and `a6xx_gpu.h` for GMU state, generated register definitions, GPU identification helpers, and register accessors.
- Uses Linux circular-buffer, completion, allocation, DMA ordering, spinlock, and device-managed allocation primitives.
- Uses Qualcomm command DB and TCS helpers (`cmd_db_read_addr()`, `BCM_TCS_CMD()`) to translate BCM names/votes into firmware bandwidth commands.
- Depends on `adreno_is_*()` helpers and `struct a6xx_info` catalog data to choose chip-specific bandwidth/perf table formats.

## Integration points
- Called from GMU/GPU initialization code to prepare HFI queues before firmware communication and to send boot-time tables after GMU firmware is alive.
- `a6xx_hfi_set_freq()` is the runtime GMU vote path for GPU frequency and bandwidth index changes.
- `a6xx_hfi_send_prep_slumber()` integrates with GMU suspend/slumber sequences.
- Queue history and empty-queue diagnostics feed devcoredump/crashdec workflows, while timeout handling coordinates with `fault_coredump_done` during GPU faults.
- A8xx support is partly integrated here through `a8xx_hfi_send_perf_table()` and `adreno_is_a8xx()` selection, despite the filename being A6xx.

## Risks
- The HFI structs are packed firmware ABI; field order, sizes, sequence encoding, and queue alignment must not drift from firmware expectations.
- `a6xx_hfi_queue_read()` uses `BUG_ON()` when firmware advertises a larger message than the caller buffer, intentionally turning corruption into a kernel crash.
- Hard-coded bandwidth tables contain register addresses and vote values; copy errors can break power management or bus scaling for one target.
- `a8xx_hfi_send_perf_table()` allocates with `kzalloc()` but does not check for allocation failure before dereferencing `tbl`.
- Timeout recovery assumes GMU interrupt status and `fault_coredump_done` behavior are coherent; changes in fault handling can leave HFI waits stuck or noisy.

## Test/build signals
- A normal build should catch missing message IDs, struct definitions, generated register names, or helper prototypes.
- Runtime boot logs should show no HFI timeout, unexpected response, queue-empty, or firmware-error messages during GMU start.
- Frequency scaling and suspend/resume exercise `a6xx_hfi_set_freq()` and `a6xx_hfi_send_prep_slumber()`.
- Device-specific validation must include at least one legacy GMU path, a non-legacy A6xx/A7xx path, and an A8xx path because startup and perf-table formats diverge.
