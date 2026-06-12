# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_params.c

## Purpose
`sh_css_params.c` is the main host-side ISP parameter manager for AtomISP CSS. It owns default ISP parameter initialization, per-stream and per-frame ISP config application, conversion of host tables to ISP/DDR formats, parameter-set queuing to SP firmware, statistic/metadata allocation helpers, GDC LUT handling, and UDS/crop/DVS support.

## Important APIs/Data Structures
Important exported APIs include stream/pipe ISP config setters/getters, `ia_css_stream_isp_parameters_init()`, `ia_css_stream_isp_parameters_uninit()`, `sh_css_params_init()`, `sh_css_params_uninit()`, `sh_css_param_update_isp_params()`, `sh_css_invalidate_params()`, `ia_css_dequeue_param_buffers()`, table alloc/free helpers for morph/shading/statistics/DVS/metadata, GDC LUT APIs, `sh_css_store_sp_group_to_ddr()`, `sh_css_store_sp_stage_to_ddr()`, `sh_css_store_isp_stage_to_ddr()`, and `sh_css_update_uds_and_crop_info()`. Core state includes global DDR pointers (`sp_ddr_ptrs`, `xmem_sp_group_ptrs`, stage pointer arrays), `default_gdc_lut`, `zoom_table`, per-stream `struct ia_css_isp_parameters`, `struct sh_css_ddr_address_map`, and `struct ia_css_isp_parameter_set_info`.

## Control Flow
Global init allocates SP group/stage DDR blocks, initializes default tables, and clears global parameter-set counters. Per-stream init creates an ISP-parameters object, loads default configs, allocates baseline DDR buffers, and creates per-pipe references to the shared DDR address map. Config setters copy user/default config into `ia_css_isp_parameters`, mark changed flags, and call `sh_css_param_update_isp_params()` when committing. Parameter update iterates stream pipes, processes zoom/motion per pipeline, runs changed kernel parameter processors per stage, writes special tables and memory initializers into DDR, creates a referenced parameter-set info block, enqueues it to the SP buffer queue, sends a psys event, and dequeues old parameter sets for refcount cleanup.

## Dependencies
This file has the broadest dependency surface in this group: HMM memory, refcounting, buffer queues, SP events, GDC/VAMEM/HMEM/HRT devices, stream/pipe/pipeline APIs, shading and DVS helpers, firmware/private CSS structs, and many ISP kernel host interfaces for both ISP1 and ISP2 parameter IDs. It also uses `sh_css_defs.h`, `sh_css_frac.h`, `sh_css_param_shading.h`, and `sh_css_param_dvs.h` directly.

## Integration Points
It is the integration point between public CSS configuration APIs and firmware-visible parameter memory. It consumes selected pipeline stages and binaries, uses kernel-specific parameter processors to fill ISP memory initializers, stores data through HMM, and notifies SP firmware through queue events. It also provides allocation helpers for statistics and metadata buffers that are exchanged through SP-to-host buffer queues.

## Risks
The file is large and stateful, with many changed flags, reference-counted HMM pointers, and special cases for shading, FPN, MACC, DVS 6-axis, morph tables, and zoom regions. Error handling often continues after recording errors to support internal testing, which can obscure partial failures. Several paths rely on assertions for pointer/dimension validity. Parameter queue growth is guarded only by a temporary enqueue/dequeue count assertion. The source also contains visible duplicated/comment artifacts and a suspicious extra brace near the FPN getter region, so build coverage is important.

## Test/Build Signals
Strong build signals include compilation against all ISP kernel host interfaces and link availability for queue, HMM, GDC, SP, and pipeline helpers. Runtime validation should cover global init/uninit, stream parameter init/uninit, global and per-frame ISP config commits, SP-not-running behavior, parameter enqueue/dequeue/refcount cleanup, shading/FPN/MACC/morph/DVS table updates, metadata/statistics allocation/free, GDC LUT setup, and UDS/crop calculations with and without zoom regions.
