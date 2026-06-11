# Research: sources/libbpf/include/uapi/linux/netdev.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/netdev.h`
Purpose: auto-generated generic-netlink UAPI header for the `netdev` family. It defines feature bitmasks, queue/NAPI/page-pool schema enums, command IDs, and multicast group names.

Important symbols/configuration: `NETDEV_FAMILY_NAME`, `NETDEV_FAMILY_VERSION`, feature enums `netdev_xdp_act`, `netdev_xdp_rx_metadata`, `netdev_xsk_flags`, queue-related enums, large attribute ID enums like `NETDEV_A_DEV_*`, `NETDEV_A_PAGE_POOL_*`, `NETDEV_A_NAPI_*`, `NETDEV_A_QUEUE_*`, `NETDEV_A_QSTATS_*`, and command enum `NETDEV_CMD_*`.

Dependencies/integration: generated from `Documentation/netlink/specs/netdev.yaml`; this is schema output, not hand-maintained logic. Consumers should align message construction/parsing with the generated attribute IDs and command set.

Risks/study notes: because it is generated, local edits would be overwritten; regeneration source is documented in comments. Numeric gaps in some enums are deliberate ABI/layout choices, not mistakes.
