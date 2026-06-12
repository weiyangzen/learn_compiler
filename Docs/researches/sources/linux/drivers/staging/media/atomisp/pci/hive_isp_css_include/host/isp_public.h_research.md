# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/isp_public.h

## Purpose
This file declares ISP control-store, DMEM access, IRQ enable, readiness, start, sleep, and wake helpers.

## Important APIs/Data Structures
Directly visible functions are `cnd_isp_irq_enable`, `isp_ctrl_store`, `isp_ctrl_load`, `isp_ctrl_getbit`, `isp_ctrl_setbit`, `isp_ctrl_clearbit`, `isp_dmem_store`, `isp_dmem_load`, `isp_dmem_store_uint32`, `isp_dmem_load_uint32`, `isp_2w_cat_1w`, `isp_is_ready`, and 3 more. Directly visible data structures, enums, or typedefs are None declared directly in this file. Notable macros include `__ISP_PUBLIC_H_INCLUDED__`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `type_support.h`, `system_local.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
