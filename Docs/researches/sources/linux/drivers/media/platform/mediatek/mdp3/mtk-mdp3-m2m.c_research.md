# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.c

## Purpose
Implements the MDP3 V4L2 mem2mem video node. It exposes format, buffer, selection, and transform controls to userspace, converts queued V4L2 buffers into MDP firmware frame parameters, invokes the VPU planner, and submits CMDQ work.

## Important APIs/Data Structures
The main exported functions are `mdp_m2m_device_register`, `mdp_m2m_device_unregister`, and `mdp_m2m_job_finish`. Internal API tables include `mdp_m2m_qops`, `mdp_m2m_ioctl_ops`, `mdp_m2m_fops`, and `mdp_m2m_ops`. Per-context helpers manage `struct mdp_m2m_ctx`, V4L2 controls for hflip/vflip/rotation, vb2 queue setup, and format/selection calls.

## Control Flow
Open allocates a context, gets an ID, initializes V4L2 fh, controls, mem2mem context, frame parameters, and default output/capture formats. Streaming validates scaling once both queues are active and lazily initializes the shared VPU. `device_run` builds one input and one output `img_ipi_frameparam`, calls `mdp_vpu_process`, converts firmware output into an `mdp_cmdq_param`, waits for outstanding jobs, and sends CMDQ work. Completion removes one source and destination buffer, copies metadata, marks state, and finishes the mem2mem job.

## Dependencies
Uses V4L2 ioctl/event/mem2mem, vb2 DMA-contig, MDP3 core, VPU, regs helpers, and CMDQ send declarations from the MDP3 stack. It depends on `mdp_try_fmt_mplane`, `mdp_try_crop`, `mdp_check_scaling_ratio`, and buffer mapping helpers from `mtk-mdp3-regs.c`.

## Integration Points
Registered by `mtk-mdp3-core.c` after device setup. It owns the `/dev/video*` operations and is the bridge from userspace queues to VPU planning and CMDQ execution. `mdp_m2m_job_finish` is called by the CMDQ completion path to return buffers with `VB2_BUF_STATE_DONE`.

## Risks
Only one capture output is used even though underlying structs can describe more. VPU init state is per context but VPU resources are shared and reference-counted in `mdp_dev`. Scaling checks use integer division and must avoid zero-sized rectangles through earlier validation. Error paths must return both source and destination buffers to prevent mem2mem stalls.

## Test/Build Signals
V4L2 compliance should cover querycap, format enumeration, try/s/g format, selections, controls, and streaming. Runtime signals include successful default format setup, no `Out of scaling range` errors for valid transforms, VPU process success, CMDQ send success, and paired source/destination buffer completion.
