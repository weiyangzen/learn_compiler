# Research: sources/linux/include/uapi/linux/psample.h

## Purpose
Defines the generic-netlink ABI for packet sampling metadata and sampled packet delivery.

## Important APIs/Data Structures
Exports sample attributes (`PSAMPLE_ATTR_*`), commands (`PSAMPLE_CMD_SAMPLE`, group get/new/delete), tunnel key attributes, multicast group names, `PSAMPLE_GENL_NAME`, and `PSAMPLE_GENL_VERSION`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: none found in this header. Representative enums: `psample_command`, `psample_tunnel_key_attr`. Representative macros: `__UAPI_PSAMPLE_H`, `PSAMPLE_ATTR_MAX`, `PSAMPLE_NL_MCGRP_CONFIG_NAME`, `PSAMPLE_NL_MCGRP_SAMPLE_NAME`, `PSAMPLE_GENL_NAME`, `PSAMPLE_GENL_VERSION`.

## Control Flow
Kernel producers emit sampled packets with metadata to the `packets` multicast group and manage sampling groups through config commands; userspace decodes attributes for interface, rate/probability, original size, tunnel metadata, timestamps, latency, and cookies.

## Dependencies
Self-contained netlink constant header; relies on generic-netlink conventions outside this file. Include guard: `__UAPI_PSAMPLE_H`.

## Integration Points
Used by tc sample action, switchdev/offload sampling, packet telemetry collectors, and userspace generic-netlink consumers.

## Risks
Attribute numbering and nested tunnel-key semantics must remain stable. Sampling rate versus probability interpretation is controlled by an attribute flag, so consumers must distinguish the two encodings.

## Test/Build Signals
Signals include generic-netlink family dumps, sample packet decode tests, tc sample action tests, tunnel metadata round trips, and userspace compile compatibility.
