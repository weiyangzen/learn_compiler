# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isp_param/interface/ia_css_isp_param_types.h

## Purpose
This header defines the parameter memory taxonomy and descriptor layouts used for ISP configuration, state, and late-bound parameter blobs.

## Important APIs/data structures
`enum ia_css_param_class` defines PARAM, CONFIG, and STATE classes. Segment matrices are `ia_css_isp_param_host_segments`, `ia_css_isp_param_css_segments`, and `ia_css_isp_param_isp_segments`, each indexed by parameter class and ISP memory. `ia_css_isp_parameter`, `ia_css_isp_param_memory_offsets`, and `union ia_css_all_memory_offsets` describe firmware offset tables.

## Control flow
The types are passive descriptors. Allocation code fills sizes and addresses, firmware loading maps class offsets into `ia_css_all_memory_offsets`, and copy code traverses class/memory matrices.

## Dependencies
It depends on CSS public types, platform support, and system memory constants. It aliases `IA_CSS_ISP_DMEM` and `IA_CSS_ISP_VMEM` to memory zero variants and maps `IA_CSS_NUM_ISP_MEMORIES` to `IA_CSS_NUM_MEMORIES`.

## Integration points
`isp_param.c` implements manipulation of these structures. Firmware binary metadata and pipeline parameter setup use the offset union.

## Risks
All descriptors are fixed-size matrices based on global memory counts, so enum/count drift can corrupt indexing. Disabled parameter blocks are represented by size zero and must be respected by callers.

## Test/build signals
Build coverage should catch missing memory offset types and count macros. Tests should verify class count, offset alignment, and correct descriptor indexing for every class and memory.
