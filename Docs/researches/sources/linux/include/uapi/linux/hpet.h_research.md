# Research: sources/linux/include/uapi/linux/hpet.h

## Purpose
This header defines the minimal user ABI for HPET timer information. It provides the `hpet_info` structure and constants describing periodic timer capability and maximum timer blocks.

## Important APIs and Data Structures
`struct hpet_info` reports HPET timer frequency, timer number, flags, and hardware revision. `HPET_INFO_PERIODIC` marks periodic-capable comparators, and `MAX_HPET_TBS` bounds timer blocks.

## Control Flow
There is no executable code. User space obtains HPET information through the HPET device interface and interprets capability flags and frequency fields using this structure.

## Dependencies
It includes `<linux/compiler.h>` for UAPI annotation support.

## Integration Points
The header integrates with the HPET character-device API and timer tools that need hardware timing characteristics.

## Risks
The structure is small but ABI-sensitive. Consumers must not assume periodic mode is available unless `HPET_INFO_PERIODIC` is set, and timer block counts are bounded by the exported maximum.

## Test and Build Signals
Build signals include HPET tools compiling against the header. Runtime signals include successful info queries, plausible frequency values, correct timer index reporting, and periodic capability matching hardware support.
