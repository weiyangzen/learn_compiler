# Research: sources/linux/include/linux/netfilter_bridge/ebtables.h

## Purpose
Declares the in-kernel ebtables bridge filtering interface, including bridge match, watcher, target, table, and traversal support structures.

## Important APIs/Data Structures
`ebt_match`, `ebt_watcher`, and `ebt_target` describe extension callbacks and metadata. `ebt_chainstack` tracks jumps into user-defined chains. `ebt_table_info` stores entries, hook chain starts, chain stacks, and counters. `ebt_table` stores registered table metadata, locking, private data, hook ops, and module ownership. APIs include table register/unregister/pre-exit, `ebt_do_table()`, target validation, and template registration.

## Control Flow
Bridge packets enter a registered ebtables table through hook ops. Table traversal evaluates matches, runs watcher targets for side effects, invokes targets for verdicts, and uses `ebt_chainstack` for user-defined chain jumps.

## Dependencies
Depends on interface/Ethernet definitions and UAPI ebtables structures. It also references x_tables match/target structures and bridge hook counts through included headers.

## Integration Points
Connects bridge netfilter hooks to ebtables extensions and shares concepts with x_tables while retaining bridge-specific callback signatures.

## Risks
Jump stack handling must prevent invalid recursion and preserve correct chain return behavior. Rule alignment through `EBT_ALIGN` must match ABI expectations. Extension callbacks can hotdrop or return invalid verdicts if validation is incomplete.

## Test/Build Signals
Builds with ebtables/bridge netfilter. Tests should cover base chains, user-defined chain jumps, watcher side effects, invalid target rejection, table unregister pre-exit, and rule counter updates.
