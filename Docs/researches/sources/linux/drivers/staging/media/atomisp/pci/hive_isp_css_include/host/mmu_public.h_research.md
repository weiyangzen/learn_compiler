# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/mmu_public.h

## Purpose
This file declares CSS MMU page-table-base, cache invalidation, and register access helpers.

## Important APIs/Data Structures
Directly visible functions are `mmu_set_page_table_base_index`, `mmu_get_page_table_base_index`, `mmu_invalidate_cache`, `mmu_invalidate_cache_all`, `mmu_reg_store`, `mmu_reg_load`. Directly visible data structures, enums, or typedefs are None declared directly in this file. Notable macros include `__MMU_PUBLIC_H_INCLUDED__`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `system_local.h`, `device_access.h`, `assert_support.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
