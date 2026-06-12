# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param.h

## Purpose
This header declares helpers for describing, allocating, initializing, copying, and enabling ISP parameter memory segments across host, CSS DDR, and ISP address spaces.

## Important APIs/data structures
The API includes setter/getter triplets for host/CSS/ISP segment descriptors, `ia_css_init_memory_interface()`, `ia_css_isp_param_allocate_isp_parameters()`, `ia_css_isp_param_destroy_isp_parameters()`, `ia_css_isp_param_load_fw_params()`, `ia_css_isp_param_copy_isp_mem_if_to_ddr()`, and `ia_css_isp_param_enable_pipeline()`. Types are defined in `ia_css_isp_param_types.h`.

## Control flow
Callers populate initializer descriptors, allocate host and CSS backing memory, load firmware offset pointers, copy host parameter images into DDR, then clear the pipeline-disable bit in DMEM parameters.

## Dependencies
The header depends on CSS error codes and ISP parameter type definitions. Implementation depends on HMM and pipeline-related constants.

## Integration points
Pipeline setup and firmware/binary loading use this interface to prepare parameter memory consumed by ISP stages.

## Risks
The API exposes raw indices for parameter class and memory without visible bounds checks in declarations. Host/CSS size mismatches are detected only during copy.

## Test/build signals
Build coverage should catch memory enum/type drift. Tests should allocate/destroy all parameter classes, verify no leaks on partial allocation failure, load firmware offsets, and copy each memory class to DDR.
