# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_vbif.c

## Purpose
`dpu_hw_vbif.c` implements the VBIF hardware wrapper for memory-interface controls. It clears VBIF errors, programs memory type, outstanding transaction limits, halt control, QoS remapping, and write-gather enable per XIN client.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_vbif_init()`. The ops table binds `set_limit_conf`, `get_limit_conf`, `set_halt_ctrl`, `get_halt_ctrl`, optional `set_qos_remap`, `set_mem_type`, `clear_errors`, and `set_write_gather_en`. The central object is `struct dpu_hw_vbif`, containing a register map, catalog pointer, and ops table.

## Control Flow
Initialization allocates a wrapper, sets the VBIF MMIO base directly, stores catalog caps, and binds ops based on feature bits. Limit configuration chooses read/write base registers, then indexes byte fields by XIN ID. QoS remap writes both RP and LVL remap register spaces. Error clearing reads pending/source masks and writes their union to clear.

## Dependencies
It depends on DRM-managed allocation, DPU HWIO/util register macros, and catalog VBIF feature data. It uses `MAX_XIN_COUNT` from catalog context.

## Integration Points
`dpu_kms.c` initializes one VBIF wrapper, and `dpu_vbif`/plane paths use it for memory type, OT limit, QoS remap, and error handling. Debugfs initialization in KMS exposes VBIF-related state through separate code.

## Risks
Some helpers do not guard every invalid XIN value; limit and halt functions assume callers provide valid indexes. Memory type supports only up to 16 XIN fields across two registers. QoS remap depends on catalog `qos_rp_remap_size`.

## Test/Build Signals
Build signals include matching catalog fields and VBIF ops declarations. Runtime signals include stable bandwidth behavior, correct QoS remap for RT/NRT clients, no VBIF pending/source errors after clear, and valid OT limit readback.
