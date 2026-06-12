# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.c

## Purpose
`s5p_mfc_opr_v5.c` implements the `s5p_mfc_hw_ops` backend for MFC v5 hardware. It allocates v5-specific context/shared/codec buffers, computes DPB and source sizes, programs legacy registers and shared-memory offsets, runs decoder/encoder state machines, clears interrupts, and reads firmware result registers.

## Important APIs/Data Structures
- `s5p_mfc_ops_v5` is the exported v5 operation table returned by `s5p_mfc_init_hw_ops_v5()`.
- `OFFSETA()` and `OFFSETB()` convert DMA addresses in bank L/R into v5 register offsets.
- `s5p_mfc_write_info_v5()` and `s5p_mfc_read_info_v5()` access the per-instance shared-memory area using `enum MFC_SHM_OFS` offsets.
- Buffer helpers allocate decoder descriptor buffers, instance buffers, shared memory, and codec-private bank1/bank2 work areas.
- Size calculators handle v5 NV12M/NV12MT encoder sources and decoder DPB/MV sizes.
- Register programming functions set decoder stream/frame buffers, encoder stream/frame/reference buffers, and codec parameters.

## Control Flow
Allocation is driven by context type and codec mode. Decoder paths allocate descriptor/shared/context memory and codec-specific scratch/MV buffers; encoder paths calculate reconstruction/reference sizes and split allocations across the two v5 memory banks. Initialization writes shared-buffer and stream-buffer addresses, then issues channel commands by writing `S5P_FIMV_SI_CH0_INST_ID`.

`s5p_mfc_try_run_v5()` is the central scheduler. It refuses work during suspend, takes `dev->hw_lock`, selects a runnable context, enables the clock, clears context interrupt flags, and dispatches by context type and state. Decoder states cover open/close, header parse, initial DPB setup, normal frames, final frames, and resolution-change phases. Encoder states cover open/close, sequence-header setup, normal frames, and finishing. If dispatch fails before hardware is actually scheduled, the function unlocks hardware and turns the clock back off.

Frame execution programs source/destination buffers from vb2 queues, marks buffers as used, detects zero-byte/EOS buffers, and sends either normal frame or last-frame commands. Completion and buffer return are handled by higher-level post-frame callbacks in the encoder/decoder code.

## Dependencies
The file depends on v5 register definitions from common headers, MFC command helpers, interrupt helpers, PM clock helpers, DMA/cache barriers, firmware command constants, V4L2 pixel formats, and memory-bank layout. It relies on shared-memory offsets declared in `s5p_mfc_opr_v5.h`.

## Integration Points
`s5p_mfc_opr.c` installs this backend for non-v6 hardware. Common V4L2 encoder/decoder paths call the operations via `dev->mfc_ops`. Interrupt handling reads v5 status through callbacks such as `get_int_reason`, `get_int_err`, `get_enc_strm_size`, and decode display/status accessors.

## Risks
The v5 path uses bank-relative offsets rather than direct DMA addresses, so incorrect bank selection or base-address math corrupts register programming. Shared-memory reads/writes require barriers and correct offsets. Many buffer-size calculations are codec-specific; undersizing causes firmware or DMA failures. The scheduler must balance `hw_lock` and clock gating exactly when no command is submitted.

## Test/Build Signals
Build verifies the v5 operation table matches `struct s5p_mfc_hw_ops`. Runtime validation should cover v5 decode and encode for H.264, MPEG4, H263, VC1, and MPEG2 where supported, sequence/header parse, resolution change, EOS/last-frame handling, interrupt reason translation, and bank1/bank2 allocation cleanup.
