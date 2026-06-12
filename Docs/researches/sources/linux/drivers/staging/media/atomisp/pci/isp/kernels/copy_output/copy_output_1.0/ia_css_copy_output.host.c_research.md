# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.c

## Purpose
This host implementation belongs to the `copy_output/copy_output_1.0` atomisp ISP kernel area and documents the host-side contract for copy-output frame routing. It implements `ia_css_copy_output_config`, `ia_css_copy_output_configure`.

## Important APIs and Data Structures
- Function definitions: `ia_css_copy_output_config`, `ia_css_copy_output_configure`.
- Function declarations: `ia_css_configure_copy_output`.
- Macros/constants: `IA_CSS_INCLUDE_CONFIGURATIONS`.
- File-scope data: `default_config`.

## Control Flow
- Configuration routines initialize default tables or host-visible objects before the rest of the pipeline consumes them.

## Dependencies
- Direct includes: `ia_css_copy_output.host.h`, `ia_css_binary.h`, `type_support.h`, `ia_css_isp_configs.h`, `isp.h`.
- Includes that are also in this work item by basename: `ia_css_copy_output.host.h`.
- Other included contracts referenced by name: `ia_css_binary.h`, `type_support.h`, `ia_css_isp_configs.h`, `isp.h`.
- Notable compile-time symbols referenced: `IA_CSS_INCLUDE_CONFIGURATIONS`.

## Integration Points
- Integrated by the atomisp host pipeline when preparing ISP binary parameters and when tracing kernel configuration.
- Its externally visible surface should stay synchronized with the matching `.host.h` declaration file in the same kernel family.
- Same-directory companions in this work item: `ia_css_copy_output.host.h`, `ia_css_copy_output_param.h`.

## Risks
- Macro constants may encode table sizes, fractional precision, or hardware limits; consumers must be rebuilt and validated if they change.

## Test and Build Signals
- Source size: 37 lines; generated report is based only on this listed file and its literal include/declaration text.
- Build signal: this implementation should compile when its direct includes provide the referenced structs, helper macros, and debug/table functions.
