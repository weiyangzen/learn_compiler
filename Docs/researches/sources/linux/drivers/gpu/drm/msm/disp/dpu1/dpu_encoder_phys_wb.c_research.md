# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys_wb.c

## Purpose
`dpu_encoder_phys_wb.c` implements the DPU writeback physical encoder. It maps DRM writeback jobs into DPU WB hardware programming, prepares framebuffer addresses and formats, configures QoS/VBIF, connects CDM/CWB paths, handles WB_DONE completion, and exposes writeback-specific physical encoder operations.

## Important APIs/Data Structures
The main state is `struct dpu_encoder_phys_wb`, including WB IRQ refcount, timeout count, `dpu_hw_wb_cfg`, current writeback connector/job, and destination layout. Important functions include `dpu_encoder_phys_wb_prepare_wb_job()`, `dpu_encoder_phys_wb_setup_fb()`, `dpu_encoder_phys_wb_setup_ctl()`, `_dpu_encoder_phys_wb_update_flush()`, `dpu_encoder_phys_wb_prepare_for_kickoff()`, and `dpu_encoder_phys_wb_wait_for_commit_done()`.

## Control Flow
Writeback job preparation prepares the framebuffer, populates DPU plane sizes and addresses, stores dimensions and plane count, and handles planar Cb/Cr ordering. Kickoff preparation queues the DRM writeback job, configures OT limits, QoS remap and LUTs, WB ROI/format/address/CDP, CDM for WB output, optional CWB, CTL topology, and pending flush bits. WB_DONE IRQ signals frame done, vblank, writeback completion, decrements kickoff count, and wakes waiters.

## Dependencies
The file depends on DRM writeback, framebuffer helpers, DPU format layout helpers, CTL/WB/MDP clock force control, VBIF QoS APIs, CDM/CWB encoder helpers, merge3d, DPU IRQ core, DPU CRTC state helpers, and snapshot capture for timeout diagnostics.

## Integration Points
It is created by `dpu_encoder_phys_wb_init()` and plugs into the shared encoder ops with writeback job preparation/cleanup and validity checks. It integrates with CTL via `setup_intf_cfg()` and WB flush ops, with DRM through `drm_writeback_queue_job()` and `drm_writeback_signal_completion()`, and with memory management through `msm_framebuffer_prepare()` and cleanup.

## Risks
If `wb_job` or `wb_conn` is missing, kickoff preparation logs and returns without programming. Timeout handling signals completion with an error frame event and requests hardware reset. Earlier-than-DPU-5 teardown lacks legacy reset implementation. Framebuffer preparation failures can leave `wb_job` set until cleanup, so caller ordering matters.

## Test/Build Signals
Compile should validate writeback op hooks and WB config structure usage. Runtime signals include successful writeback capture, WB_DONE IRQ delivery, no `wb_done_timeout_cnt` growth, correct output plane layout for UBWC/linear and planar formats, and clean framebuffer cleanup after each job.
