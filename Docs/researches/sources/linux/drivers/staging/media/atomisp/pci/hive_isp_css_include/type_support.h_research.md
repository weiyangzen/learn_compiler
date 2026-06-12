# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_include/type_support.h

## Purpose
This file centralizes CSS integer-width, boolean, address, bit-count, and host-address type support on top of Linux types.

## Important APIs/Data Structures
Directly visible functions are None declared directly in this file. Directly visible data structures, enums, or typedefs are None declared directly in this file. Notable macros include `__TYPE_SUPPORT_H_INCLUDED__`, `IA_CSS_UINT8_T_BITS`, `IA_CSS_UINT16_T_BITS`, `IA_CSS_UINT32_T_BITS`, `IA_CSS_INT32_T_BITS`, `IA_CSS_UINT64_T_BITS`, `CHAR_BIT`, `HOST_ADDRESS(x)`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `linux/errno.h`, `linux/limits.h`, `linux/types.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
