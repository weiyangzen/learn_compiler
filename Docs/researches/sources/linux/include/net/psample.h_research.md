# Research: sources/linux/include/net/psample.h

## Purpose
Declares packet sampling groups, sampling metadata, and the optional psample packet reporting API.

## Important APIs/Data Structures
`struct psample_group`, `struct psample_metadata`, `psample_group_get/take/put`, and `psample_sample_packet` with an inline no-op when disabled.

Source inventory: 6 structs, 0 enums, 0 callback typedefs, 0 macros, and 4 function declarations or inline helpers. Representative structs: `psample_group`, `list_head`, `net`, `rcu_head`, `psample_metadata`, `sk_buff`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `psample_group_get`, `psample_group_take`, `psample_group_put`, `psample_sample_packet`.

## Control Flow
Callers acquire a group for a net namespace, fill metadata such as truncation/original sizes and rates, then submit sampled SKBs to the psample generic-netlink implementation.

## Dependencies
The header includes `<uapi/linux/psample.h>`, `<linux/list.h>`. Its include guard is `__NET_PSAMPLE_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Used by classifiers, actions, switchdev/offload paths, and packet sampling implementations that report samples to user space.

## Risks
The API is config-optional. Callers must tolerate no-op builds and preserve group reference ownership when sampling asynchronously.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/psample.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
