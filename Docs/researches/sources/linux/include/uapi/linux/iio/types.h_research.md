# Research: sources/linux/include/uapi/linux/iio/types.h

## Purpose
Enumerates IIO channel types, modifiers, event types, and event directions shared by sensor drivers and user space.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_IIO_TYPES_H_`, 0 object-like macros, 0 function-like macros, 0 named struct/union declarations, 4 enum declarations. Named structures/unions: none. Enum namespaces: `iio_chan_type`, `iio_modifier`, `iio_event_type`, `iio_event_direction`. Function-like helper macros: none. Dominant constant families: none.

Representative constants and aliases:
- No object-like constants are defined locally.

## Control Flow
No runtime flow is encoded; drivers and tools use enum values to label channels and events consistently.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: none. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
IIO sysfs attributes, event code construction, buffer scan descriptions, and userspace sensor libraries depend on these enums.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Enum ordinal stability is the ABI; inserting values in the wrong place or confusing modifiers with channel types breaks user-space decoding.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IIO ABI tests, sysfs/event decoding checks, and builds including events.h are signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
