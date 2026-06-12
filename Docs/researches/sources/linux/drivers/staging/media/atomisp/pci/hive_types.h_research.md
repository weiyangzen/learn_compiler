# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_types.h

## Purpose
This file defines Hive/HRT scalar, address, boolean, and MMIO id types used by generated CSS hardware code.

## Important APIs/Data Structures
Directly visible functions are None declared directly in this file. Directly visible data structures, enums, or typedefs are `hive_bool`, `hive_int8`, `hive_int16`, `hive_int32`, `hive_int64`, `hive_uint8`, `hive_uint16`, `hive_uint32`, `hive_uint64`, `hrt_data`, `hrt_address`, `hive_sim_address`, and 27 more. Notable macros include `_HRT_HIVE_TYPES_H`, `hive_false`, `hive_true`, `HRT_DATA_WIDTH`, `HRT_ADDRESS_WIDTH`, `HRT_DATA_BYTES`, `HRT_ADDRESS_BYTES`, `SIZEOF_HRT_REG`.

## Control Flow
The file is primarily declarative, so control flow is either compile-time inclusion through its guard or caller-driven through the declared APIs. Callers supply device ids, addresses, buffers, or configuration objects; the implementation behind these declarations performs register access, memory movement, state queries, event dequeueing, or configuration copying as appropriate for the module.

## Dependencies
The direct dependencies are `version.h`. These bind the file to CSS type support, system-local device identifiers, Linux kernel types, or adjacent CSS public/private interfaces visible from this file.

## Integration Points
This file is part of the AtomISP CSS host interface. It is consumed by higher-level CSS pipeline, firmware, ISP, SP, input-system, IRQ, or memory-management code that needs the functions or data contracts named above.

## Risks
The main risk is ABI drift between host declarations and firmware/generated CSS expectations. Register offsets, packed bit fields, memory sizes, and structure layouts must stay synchronized with the firmware side. Several APIs operate on raw device addresses or ISP memory pointers, so invalid caller input can become register corruption, stale cache contents, or malformed event/configuration data.

## Test/Build Signals
Build coverage comes from compiling the AtomISP PCI staging driver with this header in the include path. Useful signals are successful type checking of the listed APIs, static-size assertions where present, and runtime traces showing register access, event, IRQ, memory, or configuration paths accepting and returning expected values.
