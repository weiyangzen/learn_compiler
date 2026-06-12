# Research: sources/linux/sound/soc/intel/avs/skl.c

## Purpose
`skl.c` implements Skylake/cAVS 1.5-specific DSP operations for AVS. It handles SKL IPC interrupts, CLDMA interrupts, log buffer status, coredumps, unsupported D0ix operations, and publishes the `avs_skl_dsp_ops` table.

## Important APIs/data structures
- `avs_skl_ipc_interrupt()` processes SKL HIPC acknowledgement and response registers.
- `avs_skl_dsp_interrupt()` dispatches CLDMA and IPC interrupt status from `AVS_ADSP_REG_ADSPIS`.
- `avs_skl_log_buffer_offset()` maps a DSP core to its log-buffer offset.
- `avs_skl_log_buffer_status()` dumps the half of the log buffer indicated by firmware write pointer notifications.
- `avs_skl_coredump()` copies firmware registers/SRAM window data into a kernel device coredump.
- `avs_skl_dsp_ops` binds generic AVS operations to SKL power/reset/stall, CLDMA loading, log, coredump, and no-op D0ix helpers.

## Control flow
- The top-level interrupt handler reads ADSPIS, handles CLDMA first if set, then handles IPC if set, returning `IRQ_HANDLED` when either path ran.
- IPC handling clears HIPC control DONE/BUSY interrupt bits, completes host IPC completion on firmware acknowledgement, reads SKL response header words, sends them to `avs_dsp_process_response()`, acknowledges DSP busy, and re-enables interrupt control bits.
- Log-buffer status checks whether firmware logging is enabled, reads the firmware debug log write pointer for the notified core, chooses the opposite half-buffer, and schedules/logs a dump wakeup.
- Coredump allocates a full firmware-register window, copies from SRAM IO memory, and hands it to `dev_coredumpv()`.

## Dependencies
- Depends on `avs.h`, `cldma.h`, `debug.h`, `messages.h`, and `registers.h`.
- Uses `hda_cldma_interrupt()` and CLDMA loading functions for firmware/module transfer.
- Uses debug/log helpers such as `avs_logging_fw()`, `avs_log_buffer_size()`, `avs_log_buffer_addr()`, and `avs_dump_fw_log_wakeup()`.
- Uses Linux `dev_coredumpv()` and vmalloc allocation.

## Integration points
- Selected through platform ops for SKL-generation devices.
- IPC completion and response processing integrate with the common AVS IPC transport.
- CLDMA interrupt support integrates with code-loader state during firmware/module transfer.
- Debugfs logging enable paths use `avs_skl_enable_logs()` through `AVS_SET_ENABLE_LOGS_OP(skl)`.

## Risks
- SKL HIPC register acknowledgement order is hardware-sensitive.
- D0ix is intentionally unsupported; callers must tolerate no-op set/toggle behavior.
- Log buffer half selection depends on firmware write-pointer semantics and per-core SRAM layout.
- Coredump only captures the firmware register window, so deeper memory capture requires other platform support.

## Test/build signals
- Build with SKL platform support and CLDMA enabled validates symbol wiring.
- Runtime boot should exercise CLDMA load, IPC completion, and response handling.
- Debug log notification tests should produce log dumps without overrunning buffer halves.
- Firmware exception tests should produce a `dev_coredump` payload.
