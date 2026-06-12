# Research: sources/linux/drivers/media/platform/renesas/vsp1/vsp1_vspx.c

## Purpose
`vsp1_vspx.c` implements the Gen4 VSPX integration API exported to an ISP driver. It builds a fixed RPF0 -> IIF -> WPF0 pipeline, allocates VSPX-accessible buffers, prepares display-list jobs for ConfigDMA and RAW image transfers, runs jobs in single-shot mode, and reports frame completion.

## Important APIs/Data Structures
Exported GPL APIs are `vsp1_isp_init()`, `vsp1_isp_get_bus_master()`, `vsp1_isp_alloc_buffer()`, `vsp1_isp_free_buffer()`, `vsp1_isp_start_streaming()`, `vsp1_isp_stop_streaming()`, `vsp1_isp_job_prepare()`, `vsp1_isp_job_run()`, and `vsp1_isp_job_release()`. Internal `struct vsp1_vspx_pipeline` wraps `struct vsp1_pipeline`, one static partition, a mutex for start/stop, a spinlock-protected `enabled` flag, and a frame-end callback. `struct vsp1_vspx` stores the VSP1 device and fixed pipeline.

## Control Flow
Initialization wires RPF0, IIF, and WPF0 into the pipeline and installs a VSPX frame-end callback. Start validates the caller callback, enables the VSP1 device, checks WPF0 is idle, and sets `enabled`. Job preparation obtains display lists, configures IIF and WPF, optionally emits a ConfigDMA transfer for more than 16 pairs, chains a second list when needed, then configures RAW image transfer. Job run checks WPF0 command state, verifies `enabled` under spinlock, commits the display list, clears job ownership, and starts the pipeline. Stop clears `enabled`, stops the pipeline, resets the display-list manager, and releases the device.

## Dependencies
The file depends on exported ISP interface definitions from `<media/vsp1.h>`, DMA coherent allocation, display-list helpers, IIF pad constants, RWPF format handling, and pipeline APIs.

## Integration Points
An external ISP driver calls these exported APIs. Internally, RPF/WPF entity operations and `vsp1_pipeline_calculate_partition()` are reused rather than creating separate register programming paths.

## Risks
The fixed use of RPF0/WPF0 can conflict with other users if reservation assumptions fail. `enabled` is accessed from IRQ-sensitive job paths and mutex-protected start/stop paths. ConfigDMA pair count has hardware hang/corruption constraints. Prepared jobs must be released if not run.

## Test/Build Signals
Build requires VSPX/ISP interface headers and VSP1 Gen4 support. Runtime signals include successful start/stop, idle checks, coherent buffer allocation through bus master, ConfigDMA job rejection at <=16 pairs, frame-end callback delivery, and no leaked display-list jobs.
