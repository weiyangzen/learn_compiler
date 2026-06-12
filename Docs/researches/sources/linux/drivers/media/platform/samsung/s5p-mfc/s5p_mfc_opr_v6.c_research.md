# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v6.c

## Purpose
`s5p_mfc_opr_v6.c` implements the hardware backend for MFC v6 and later generations. It allocates v6+ buffers, computes codec and pixel-format sizes across v6/v7/v8/v10/v12, programs register tables, implements decoder/encoder command sequencing, and supplies result/status accessors through `struct s5p_mfc_hw_ops`.

## Important APIs/Data Structures
- `s5p_mfc_ops_v6` is the operation table returned by `s5p_mfc_init_hw_ops_v6()`.
- `s5p_mfc_init_regs_v6_plus()` fills a static `struct s5p_mfc_regs` with version-adjusted register addresses.
- Buffer allocation functions create instance buffers, device SYS_INIT context buffers, scratch/static buffers, DPB work areas, TMV/ME buffers, and encoder reconstruction buffers.
- Size helpers use `MB_WIDTH`, `MB_HEIGHT`, LCU macros, `calc_plane()`, and version-specific formulas for H.264, MPEG4/H263, VP8, HEVC, VP9, 10-bit, and 4:2:2 paths.
- Parameter writers configure common encoder options plus codec-specific H.264, MPEG4, H263, VP8, and HEVC registers.
- Status readers return interrupt reason/error, DPB counts, image dimensions, scratch sizes, encoded stream size, slice type, crop info, and picture tags.

## Control Flow
Allocation first computes geometry and codec-specific buffer sizes, then allocates bank1 coherent/generic memory for scratch, motion vectors, reconstruction, TMV, and ME storage. Decoder initialization programs CPB/DPB registers, pixel format, display delay, loop filter options, SEI parsing, and issues host-to-RISC commands through `dev->mfc_cmds`. Encoder initialization programs stream buffers and all encoder parameters, then emits a sequence-header command.

`s5p_mfc_try_run_v6()` schedules work by locking hardware, selecting a runnable context, enabling clocks, clearing context interrupt state, and dispatching by decoder or encoder state. Decoder states cover open/close, header parsing, DPB setup, flush, final frames, and resolution-change drain/reinit. Encoder states cover open/close, sequence-header production, delayed v6+ reference-buffer allocation after header production, normal/finishing frames, and NAL abort. Failure before command submission releases `hw_lock` and disables the clock.

Register initialization starts with v6 offsets and selectively overwrites or adds v7, v8, and v10+ fields. This lets later code use `dev->mfc_regs` as a normalized register map while still respecting hardware-generation differences.

## Dependencies
The file depends on Linux I/O, DMA mapping, cache barriers, MFC command/interrupt/PM helpers, common context state, version macros, V4L2 pixel formats, and register constants for v6/v7/v8/v10/v12 from the surrounding MFC headers.

## Integration Points
`s5p_mfc_opr.c` installs this backend on v6+ devices and calls `s5p_mfc_init_regs_v6_plus()`. Encoder and decoder V4L2 layers call into this file through `dev->mfc_ops`. Firmware command submission goes through `dev->mfc_cmds->cmd_host2risc`, while interrupt handling consumes the status readers and clear-int callback.

## Risks
The backend spans many hardware revisions; missing a version guard can dereference an uninitialized register pointer or use a wrong offset. Buffer sizing is complex for HEVC/VP9/10-bit/4:2:2 paths and must match firmware expectations. Some allocations are delayed until sequence header completion, so state-machine regressions can leave `pb_count` or scratch sizes unset. Clock/hardware-lock cleanup must remain symmetric on early `-EAGAIN` paths.

## Test/Build Signals
Build checks the operation table and register constants for enabled MFC versions. Runtime validation should include v6, v7, v8, v10, and v12 where available; decode DPB setup, flush and resolution change; encode sequence-header then reference-buffer setup; H.264/MPEG4/H263/VP8/HEVC encode controls; scratch-size reads from firmware; and interrupt reason/error reads through `dev->mfc_regs`.
