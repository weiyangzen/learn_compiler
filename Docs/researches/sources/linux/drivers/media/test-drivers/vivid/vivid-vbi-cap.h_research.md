# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vbi-cap.h

## Purpose
`vivid-vbi-cap.h` declares VBI capture processing, VBI format ioctl helpers, sliced capability helpers, and shared service-line filling.

## Important APIs/Data Structures
It declares raw/sliced capture processors, a sliced output processor prototype, raw and sliced capture format ioctls, sliced VBI capability query, `vivid_fill_service_lines()`, and `extern const struct vb2_ops vivid_vbi_cap_qops`.

## Control Flow
Capture kthreads call processing functions; ioctl tables call format/capability helpers; both capture and output paths use `vivid_fill_service_lines()` for sliced VBI service maps.

## Dependencies
It assumes V4L2, vb2, `struct vivid_dev`, and `struct vivid_buffer` are visible from includers.

## Integration Points
Included by VBI capture/output and capture kthread files. The output processor declaration here creates a cross-header dependency with `vivid-vbi-out.h`.

## Risks
Declaring `vivid_sliced_vbi_out_process()` here as well as in the output header can create duplicate maintenance points. `vivid_fill_time_of_day_packet()` is declared here but implemented in the generator path under a different static helper name in the listed files, suggesting a stale prototype or external implementation outside this subset.

## Test/Build Signals
Build detects missing implementation only if referenced. Runtime signals are VBI queue ops and service-line ioctl behavior.
