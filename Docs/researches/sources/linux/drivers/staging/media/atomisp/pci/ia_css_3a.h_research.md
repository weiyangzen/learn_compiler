# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_3a.h

## Purpose
This file declares host and ISP 3A statistics layouts and allocation, translation, and retrieval APIs.

## Important APIs/Data Structures
Directly visible functions are `ia_css_get_3a_statistics`, `ia_css_translate_3a_statistics`, `ia_css_isp_3a_statistics_allocate`, `ia_css_isp_3a_statistics_free`, `ia_css_3a_statistics_allocate`, `ia_css_3a_statistics_free`, `ia_css_isp_3a_statistics_map_allocate`, `ia_css_isp_3a_statistics_map_free`. Directly visible data structures, enums, or typedefs are `ia_css_3a_tables`, `ia_css_isp_3a_statistics`, `ia_css_isp_3a_statistics_map`, `ia_css_isp_3a_statistics`, `ia_css_3a_statistics`, `ia_css_isp_3a_statistics_map`. Notable macros include `__IA_CSS_3A_H`, `SIZE_OF_DMEM_STRUCT`, `SIZE_OF_VMEM_STRUCT`, `SIZE_OF_DATA_UNION`, `SIZE_OF_DATA_HMEM_STRUCT`, `SIZE_OF_IA_CSS_ISP_3A_STATISTICS_STRUCT`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `linux/build_bug.h`, `math_support.h`, `type_support.h`, `ia_css_types.h`, `ia_css_err.h`, `system_global.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
