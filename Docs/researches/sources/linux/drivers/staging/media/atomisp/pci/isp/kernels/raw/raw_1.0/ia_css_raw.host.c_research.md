# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/raw/raw_1.0/ia_css_raw.host.c

## Purpose
This host implementation belongs to the `raw/raw_1.0` atomisp ISP kernel area and documents the host-side contract for raw frame handling. It implements `ia_css_raw_config`, `ia_css_raw_configure`. The in-file comments identify this surface as: MW: These areMIPI / ISYS properties, not camera function properties

## Important APIs and Data Structures
- Function definitions: `ia_css_raw_config`, `ia_css_raw_configure`.
- Function declarations: `ia_css_configure_raw`.
- Macros/constants: `IA_CSS_INCLUDE_CONFIGURATIONS`.
- File-scope data: `default_config`.

## Control Flow
- Configuration routines initialize default tables or host-visible objects before the rest of the pipeline consumes them.
- Calls observed inside the file include `css2isp_stream_format`, `ia_css_dma_configure_from_info`, `assert`, showing helper-driven flow with limited local branching.

## Dependencies
- Direct includes: `ia_css_frame.h`, `ia_css_types.h`, `sh_css_defs.h`, `ia_css_debug.h`, `assert_support.h`, `ia_css_isp_configs.h`, `isp.h`, `isp/modes/interface/isp_types.h`, `ia_css_raw.host.h`.
- Includes that are also in this work item by basename: `ia_css_raw.host.h`.
- Other included contracts referenced by name: `ia_css_frame.h`, `ia_css_types.h`, `sh_css_defs.h`, `ia_css_debug.h`, `assert_support.h`, `ia_css_isp_configs.h`, `isp.h`, `isp/modes/interface/isp_types.h`.
- Notable compile-time symbols referenced: `IA_CSS_INCLUDE_CONFIGURATIONS`, `ISP_VEC_NELEMS`, `IA_CSS_FRAME_FORMAT_RAW_PACKED`.

## Integration Points
- Integrated by the atomisp host pipeline when preparing ISP binary parameters and when tracing kernel configuration.
- Its externally visible surface should stay synchronized with the matching `.host.h` declaration file in the same kernel family.
- Same-directory companions in this work item: `ia_css_raw.host.h`, `ia_css_raw_param.h`, `ia_css_raw_types.h`.

## Risks
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.
- Error/assert paths indicate assumptions that should be preserved around dimensions, table sizes, or pointer validity.

## Test and Build Signals
- Source size: 115 lines; generated report is based only on this listed file and its literal include/declaration text.
- Build signal: this implementation should compile when its direct includes provide the referenced structs, helper macros, and debug/table functions.
