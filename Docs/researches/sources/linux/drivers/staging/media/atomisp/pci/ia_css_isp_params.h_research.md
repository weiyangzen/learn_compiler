# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_isp_params.h

## Purpose
This generated header defines the parameter ID namespace and memory-offset layout used to map host ISP configuration into firmware-visible ISP memory sections.

## Important APIs/Data Structures
`enum ia_css_parameter_ids` names all parameter blocks from `IA_CSS_AA_ID` through `IA_CSS_XNR3_ID`. `struct ia_css_memory_offsets` groups `struct ia_css_isp_parameter` entries by memory class: `dmem`, `vmem`, `hmem0`, and `vamem0/1/2`. When `IA_CSS_INCLUDE_PARAMETERS` is defined, the header declares `ia_css_kernel_process_param[]`, individual `ia_css_set_*_config()` functions, and aggregate get/set helpers.

## Control Flow
The header itself has no executable flow, but its enum order controls the process-function dispatch table in `ia_css_isp_params.c`. The include guard and `IA_CSS_INCLUDE_PARAMETERS` gate keep full declarations available only to generated implementation users.

## Dependencies
It depends on `ia_css_stream.h`, `ia_css_binary.h`, and the broader type set pulled in through `ia_css_types.h` and kernel-specific host headers included by the implementation.

## Integration Points
Binary metadata stores an instance of `struct ia_css_memory_offsets`, and parameter update code indexes it when writing ISP memory. Public pipe and stream config paths call the declared setters through `ia_css_isp_parameters`.

## Risks
Because this is generated ABI glue, reordering enum values or changing offset struct fields without regenerating all matching tables will corrupt parameter dispatch. The file contains a "do not edit" note, so manual fixes should be treated as high risk.

## Test/Build Signals
Compile failures in `ia_css_isp_params.c` or binary metadata users indicate mismatch. Runtime validation comes from all CSS pipe modes accepting ISP configs and from parameter-memory change masks matching expected memory classes.
