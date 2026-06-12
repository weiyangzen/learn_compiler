# Research: sources/linux/include/uapi/linux/iio/events.h

## Purpose
Defines the IIO event fd ioctl, event payload structure, and macros to extract event fields from packed event codes.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_IIO_EVENTS_H_`, 1 object-like macros, 7 function-like macros, 1 named struct/union declarations, 0 enum declarations. Named structures/unions: `iio_event_data`. Enum namespaces: none. Function-like helper macros: `IIO_EVENT_CODE_EXTRACT_TYPE(mask)`, `IIO_EVENT_CODE_EXTRACT_DIR(mask)`, `IIO_EVENT_CODE_EXTRACT_CHAN_TYPE(mask)`, `IIO_EVENT_CODE_EXTRACT_CHAN(mask)`, `IIO_EVENT_CODE_EXTRACT_CHAN2(mask)`, `IIO_EVENT_CODE_EXTRACT_MODIFIER(mask)`, `IIO_EVENT_CODE_EXTRACT_DIFF(mask)`. Dominant constant families: `IIO_GET` (1).

Representative constants and aliases:
- `IIO_GET_EVENT_FD_IOCTL` = `_IOR('i', 0x90, int)`

## Control Flow
User space requests an event fd, reads iio_event_data records, and decodes the id field with IIO_EVENT_CODE_EXTRACT_* helpers.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/ioctl.h>`, `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IIO device drivers, sensor event consumers, and ioctl code shared through linux/ioctl.h use this contract.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Packed event-code bit positions are ABI; changing extraction shifts or using the wrong channel/modifier interpretation misreports sensor events.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IIO event selftests, event fd read tests, and compile coverage for ioctl helper macros are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
