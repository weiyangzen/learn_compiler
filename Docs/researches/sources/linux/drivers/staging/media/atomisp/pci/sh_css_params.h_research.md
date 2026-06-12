# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_params.h

## Purpose
This header defines the host-side parameter container for the Intel AtomISP CSS pipeline. It centralizes per-stream, per-pipe, and per-stage ISP configuration state, plus dirty flags used to decide which parameter blocks must be sent to firmware or DDR-backed parameter memory.

## Important APIs/Data Structures
`struct ia_css_isp_parameters` is the core structure. It stores UDS, optical black, shading, morphing, 3A, color, noise reduction, crop, output, DVS, and gamma/CTC/MACC tables. Its `isp_mem_params_changed`, `config_changed`, and pipe-specific flags track parameter invalidation. `struct sh_css_isp_param_configs` carries stream-level OB config. Public helpers include `ia_css_params_store_ia_css_host_data()`, `ia_css_params_store_sctbl()`, `ia_css_params_alloc_convert_sctbl()`, `sh_css_pipe_isp_config_get()`, and default GDC LUT accessors.

## Control Flow
The file has no executable flow, but it describes how callers assemble CSS parameter state: update the relevant config/table fields, set changed flags, and rely on parameter storage code to convert host structures into ISP/SP-visible memory.

## Dependencies
It depends on CSS type support, binary descriptions, legacy CSS definitions, pipeline definitions, ISP parameter IDs, UDS, crop, and optical-black parameter headers.

## Integration Points
`sh_css_sp.c` includes this header to retrieve per-pipe GDC LUTs during SP pipeline setup. Parameter generation and pipe configuration code use the declared storage helpers when preparing ISP stages.

## Risks
The structure is broad and stateful; stale dirty flags can cause firmware to reuse old parameter data. Several deprecated fields remain for compatibility, increasing risk of parallel update paths. Array dimensions depend on CSS limits such as `IA_CSS_PIPE_ID_NUM`, `SH_CSS_MAX_STAGES`, and `IA_CSS_NUM_MEMORIES`.

## Test and Build Signals
Build coverage comes from AtomISP CSS compilation. Runtime signals include correct image tuning changes per frame/pipe, valid shading-table conversion, no stale DVS/GDC state, and no out-of-bounds parameter memory updates.
