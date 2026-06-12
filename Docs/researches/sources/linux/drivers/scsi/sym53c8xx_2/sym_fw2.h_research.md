# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_fw2.h

## Purpose

`sym_fw2.h` embeds one firmware image for the Symbios/LSI 53C8xx/53C1010 SCRIPTS processor. It defines the exact layout and instruction streams for the primary on-chip script area, the secondary host-memory script area, and a small initialization/test script. The file is data-heavy rather than conventional C logic: its main job is to make label offsets stable so the C driver can patch and branch into SCRIPTS fragments by name.

## Important APIs/Data Structures

- `struct SYM_FWA_SCR` describes the primary script image. It contains scheduler, selection, command dispatch, status, completion, disconnect/reselection, data-in/data-out, and phase-mismatch fragments. The comments warn that array lengths are the ABI for label offsets.
- `struct SYM_FWB_SCR` describes the secondary script image. It contains 64-bit start support, abort selection, message parsing, negotiation responses, data overrun handling, bad-reselection handlers, phase-mismatch save helpers, and script-side data storage such as `zero`, `scratch`, `done_pos`, `startpos`, and `targtbl`.
- `struct SYM_FWZ_SCR` describes the small initialization script used for the snoop/cache coherency test.
- The static objects `SYM_FWA_SCR`, `SYM_FWB_SCR`, and `SYM_FWZ_SCR` hold arrays of `u32` SCRIPTS opcodes generated through macros such as `SCR_REG_REG`, `SCR_FROM_REG`, `SCR_LOAD_ABS`, `SCR_INT`, and address helpers like `PADDR_B`.
- Conditional blocks compile different layouts for target-role support, immediate arbitration support, and 64-bit DMA addressing mode. These conditionals affect both structure sizes and label offsets.

## Control Flow

The SCRIPTS flow begins in the `start` fragment, where the script can toggle LED state, clear `SIGP`, check the semaphore bit used by C-side recovery, and pull entries from the start queue. Selection fragments send identify/tag/negotiation messages, then command and data fragments dispatch by SCSI phase. Normal completion writes a CCB DSA into the done queue and interrupts the host, while error paths branch to programmed interrupts that are decoded in `sym_hipd.c`.

Reselection control flow is represented by `reselect`, `reselected`, `resel_lun0`, `resel_tag`, `resel_no_tag`, and bad-reselection fragments. Data transfer flow uses generated sequences sized by `SYM_CONF_MAX_SG` for `data_in` and `data_out`, with separate phase mismatch fragments `pm0_*` and `pm1_*`. `SYM_FWB_SCR` extends the flow with message-in/message-out handlers, SDTR/WDTR/PPR response entry points, abort/recovery selection, and data overrun recovery.

## Dependencies

This file depends on SCRIPTS opcode/address macros, constants, and register definitions supplied by the surrounding driver headers included before it through `sym_fw.h` and `sym_glue.h`. It relies on configuration macros such as `SYM_CONF_TARGET_ROLE_SUPPORT`, `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_IARB_SUPPORT`, `SYM_CONF_MAX_TASK`, and `SYM_CONF_MAX_SG`. The generated script labels are consumed through firmware metadata and address macros used by `sym_hipd.c` and `sym_glue.c`.

## Integration Points

`sym_hipd.c` copies the firmware images into per-HBA script memory during `sym_hcb_attach()`, calls the firmware setup/patch callbacks, binds script addresses, optionally downloads the primary and secondary images to on-chip RAM in `sym_start_up()`, and later jumps to labels such as `start`, `select`, `dispatch`, `complete_error`, `pm_handle`, and negotiation response fragments. `sym_glue.c` uses firmware label addresses indirectly when setting command data pointers in `sym_setup_data_and_start()`.

The script image is also coupled to C-side interrupt decoding. Programmed interrupts like `SIR_COMPLETE_ERROR`, `SIR_BAD_SCSI_STATUS`, negotiation failures, data overruns, and task-recovery events are emitted by these scripts and handled by `sym_int_sir()` in `sym_hipd.c`.

## Risks

The central risk is layout drift: changing any instruction count without updating the matching structure array length changes label offsets and can make all C-side script addresses wrong. Conditional compilation makes this more fragile because each feature combination has a different layout. The script arrays also encode low-level hardware ordering assumptions around start/done queues, DMA pointer save/restore, phase mismatch, and reselection; a seemingly local opcode change can corrupt command completion or recovery.

Another risk is that this file has little type-level protection. The compiler only sees `u32` arrays, so invalid SCRIPTS opcodes, wrong branch targets, or wrong data-table offsets are usually detected only by hardware behavior or driver logs.

## Test/Build Signals

Build signals are mostly compile-time: this header must be accepted under the configured feature macros and must match the C firmware wrapper that exposes sizes, bases, setup, and patch callbacks. Runtime signals include successful `sym_hcb_attach()` firmware copy/setup/bind, a passing `sym_snooptest()` using `SYM_FWZ_SCR`, successful script download when on-chip RAM is present, and normal command completion through the done queue. Failures typically surface as cache test failures, hard-error register dumps, unknown programmed interrupts, bad DSA reports, or SCSI bus resets during selection, reselection, or phase mismatch.
