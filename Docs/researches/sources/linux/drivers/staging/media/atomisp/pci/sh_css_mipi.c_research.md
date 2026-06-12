# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_mipi.c

## Purpose
`sh_css_mipi.c` calculates MIPI buffer sizes, manages per-CSI-port MIPI frame/metadata buffers, and sends those buffers to the SP for buffered-sensor input modes.

## Important APIs/Data Structures
Public functions are `ia_css_mipi_frame_calculate_size()`, `mipi_init()`, `allocate_mipi_frames()`, `free_mipi_frames()`, and `send_mipi_frames()`. Internal state is `ref_count_mipi_allocation[N_CSI_PORTS]`. The implementation operates on stream/pipe configuration, `my_css.mipi_frame_size`, `my_css.num_mipi_frames`, `my_css.mipi_frames`, and `my_css.mipi_metadata`.

## Control Flow
`ia_css_mipi_frame_calculate_size()` maps input format to bits per pixel, accounts for optional SOL/EOL markers and embedded data, distinguishes odd/even YUV420 lines, rounds to 32-byte DDR memory words, and returns the frame size. `allocate_mipi_frames()` skips modes that do not need buffers, validates the CSI port, calculates ISP2401 buffer size, reference-counts shared port allocation, allocates frame buffers and metadata buffers, and unwinds frame allocations on frame failure. `free_mipi_frames()` decrements the port refcount or frees all ports when passed `NULL`. `send_mipi_frames()` writes frame/metadata handles into host-to-SP slots and enqueues a MIPI-ready psys event.

## Dependencies
The file depends on CSS MIPI, stream, pipe, frame, input-port, stream-format, debug, SP update, and psys event APIs. It relies on constants such as `N_CSI_PORTS`, `NUM_MIPI_FRAMES_PER_STREAM`, `HIVE_ISP_DDR_WORD_BYTES`, `ISP_VEC_NELEMS`, and platform selection via `IS_ISP2401`.

## Integration Points
MIPI allocation is tied to stream creation for `IA_CSS_INPUT_MODE_BUFFERED_SENSOR`. The buffers are stored in global CSS state and handed to SP firmware through `sh_css_update_host2sp_mipi_frame()`, `sh_css_update_host2sp_mipi_metadata()`, `sh_css_update_host2sp_num_mipi_frames()`, and `ia_css_bufq_enqueue_psys_event()`.

## Risks
Several comments mark unresolved assumptions around which stream config fields should drive sizing and why padding adds `2 * ISP_VEC_NELEMS`. Metadata allocation failure returns the current `err`, which may still be success from earlier work. Shared-port refcounting differs between ISP2400 and ISP2401 and can leak or prematurely free buffers if stream lifecycle calls are unbalanced.

## Test/Build Signals
Useful runtime signals include size calculations for every supported input format, buffered-sensor allocation/free on multiple CSI ports, multi-stream sharing on ISP2401, metadata allocation, and SP-running checks in `send_mipi_frames()`. Build signals require all `my_css` fields and SP update helpers to be defined.
