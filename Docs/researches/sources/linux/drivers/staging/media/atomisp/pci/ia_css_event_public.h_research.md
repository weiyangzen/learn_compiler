# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_event_public.h

## Purpose
This file defines CSS event types and event payloads plus PSYS and ISYS event dequeue APIs.

## Important APIs/Data Structures
Directly visible functions are `ia_css_dequeue_psys_event`, `ia_css_dequeue_isys_event`. Directly visible data structures, enums, or typedefs are `ia_css_event_type`, `ia_css_event`. Notable macros include `__IA_CSS_EVENT_PUBLIC_H`, `IA_CSS_EVENT_TYPE_NONE`, `IA_CSS_EVENT_TYPE_ALL`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `type_support.h`, `ia_css_err.h`, `ia_css_types.h`, `ia_css_timer.h`, `linux/bits.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
