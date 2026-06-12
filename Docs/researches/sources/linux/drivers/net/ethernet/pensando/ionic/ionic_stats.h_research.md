# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_stats.h

## Purpose
- Defines the small descriptor and interface layer used by Ionic ethtool statistics groups.
- Provides macros for describing statistic names and offsets across LIF, port, TX, RX, queue, CQ, interrupt, and NAPI structures.

## Important APIs/Data Structures
- `struct ionic_stat_desc` stores an ethtool string name and byte offset.
- `struct ionic_stats_group_intf` contains `get_strings`, `get_values`, and `get_count` callbacks for one stats group.
- `IONIC_STAT_DESC()` and group-specific macros create offset descriptors for known struct types.
- `IONIC_READ_STAT64()` and `IONIC_READ_STAT_LE64()` read native and little-endian 64-bit counters by descriptor offset.
- Exports `ionic_stats_groups[]` and `ionic_num_stats_grps`.

## Control Flow
- Implementations build descriptor arrays with the macros, then callback code iterates those arrays to produce ethtool names and values.
- Consumer code iterates the exported stats groups and calls each interface method to size, name, and fill statistics output.

## Dependencies
- Requires `ETH_GSTRING_LEN`, `offsetof()`, and kernel integer/endian types through included driver and kernel headers.
- Depends on matching structure definitions for all macro target types, such as `struct ionic_lif_sw_stats`, `struct ionic_port_stats`, and queue-related structures.

## Integration Points
- Used by `ionic_stats.c` to implement the software stats group.
- Expected to be included by ethtool-facing code that needs the exported stats group table.
- The descriptor macros keep stats declaration coupled to the actual struct field names, making compile errors catch renamed counters.

## Risks
- Offset-based reads are type-unsafe beyond compile-time field existence; the caller must choose the correct descriptor macro for the base pointer.
- Misspelled or removed fields fail the build, while semantically wrong field selection can still compile.
- The comment spelling does not affect behavior, but the interface is narrow and should remain stable for ethtool integration.

## Test/Build Signals
- Build signal is successful expansion of all descriptor macros against current structure fields.
- Runtime signal is correct ethtool statistics string length and value alignment when `ionic_stats_groups` is consumed.
- Static analysis should focus on descriptor base type matching for each `IONIC_READ_STAT*` call.
