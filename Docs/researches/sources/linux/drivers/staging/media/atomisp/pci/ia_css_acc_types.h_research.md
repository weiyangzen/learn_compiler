# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_acc_types.h

## Purpose
This file defines CSS acceleration and firmware blob metadata, binary capabilities, memory offsets, and binary descriptors.

## Important APIs/Data Structures
Directly visible functions are None declared directly in this file. Directly visible data structures, enums, or typedefs are `ia_css_acc_type`, `ia_css_cell_type`, `ia_css_fw_type`, `ia_css_blob_descr`, `ia_css_blob_info`, `ia_css_binary_input_info`, `ia_css_binary_output_info`, `ia_css_binary_internal_info`, `ia_css_binary_bds_info`, `ia_css_binary_dvs_info`, `ia_css_binary_vf_dec_info`, `ia_css_binary_s3a_info`, and 19 more. Notable macros include `_IA_CSS_ACC_TYPES_H`, `IA_CSS_ACC_OFFSET(t, f, n)`, `IA_CSS_ACC_SP_PROG_NAME(f)`, `IA_CSS_ACC_ISP_PROG_NAME(f)`, `IA_CSS_ACC_SP_CODE(f)`, `IA_CSS_ACC_SP_DATA(f)`, `IA_CSS_ACC_ISP_CODE(f)`, `IA_CSS_ACC_ISP_SIZE(f)`, `IA_CSS_EXT_ISP_PROG_NAME(f)`, `IA_CSS_EXT_ISP_MEM_OFFSETS(f)`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `system_local.h`, `type_support.h`, `platform_support.h`, `debug_global.h`, `linux/bits.h`, `ia_css_types.h`, `ia_css_frame_format.h`, `runtime/isp_param/interface/ia_css_isp_param_types.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
