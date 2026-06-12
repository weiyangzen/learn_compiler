# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_shared/tag_global.h

## Purpose
This file defines the tag descriptor structure and bit packing constants used by host tag encoding.

## Important APIs/Data Structures
Directly visible functions are None declared directly in this file. Directly visible data structures, enums, or typedefs are `sh_css_tag_descr`. Notable macros include `__TAG_GLOBAL_H_INCLUDED__`, `TAG_CAP`, `TAG_EXP`, `TAG_NUM_CAPTURES_SIGN_SHIFT`, `TAG_OFFSET_SIGN_SHIFT`, `TAG_NUM_CAPTURES_SHIFT`, `TAG_OFFSET_SHIFT`, `TAG_SKIP_SHIFT`, `TAG_EXP_ID_SHIFT`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are None declared directly in this file. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
