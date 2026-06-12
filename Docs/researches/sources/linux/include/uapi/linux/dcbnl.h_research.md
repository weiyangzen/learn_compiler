# Research: sources/linux/include/uapi/linux/dcbnl.h

## Purpose
This header defines the netlink ABI for Data Center Bridging configuration and reporting, including IEEE 802.1Qaz ETS/PFC/APP objects, QCN data, CEE compatibility objects, and the DCB command/attribute namespace.

## Important APIs/Data Structures
Important structures include `struct ieee_ets`, `struct ieee_maxrate`, `struct ieee_qcn`, `struct ieee_qcn_stats`, `struct ieee_pfc`, `struct dcbnl_buffer`, `struct cee_pg`, `struct cee_pfc`, `struct dcb_app`, `struct dcb_peer_app_info`, and `struct dcbmsg`. Enums define DCB commands, top-level attributes, IEEE nested attributes, CEE nested attributes, PFC priority attributes, PG/TC/capability/num-TC/BCN attributes, APP attributes, and feature-configuration bits.

## Control Flow
Userspace sends DCB netlink commands to get or set state, priority groups, PFC, application mappings, IEEE/CEE DCBX parameters, buffers, congestion notification, and feature configuration. Nested attributes carry per-traffic-class, per-priority, and peer-negotiated data.

## Dependencies
The header depends on Linux fixed-width types and generic/rtnetlink DCB handling outside this file.

## Integration Points
It integrates NIC drivers, LLDP/DCBX agents, `dcb`/`iproute2` tooling, IEEE 802.1Qaz/802.1Qau features, CEE DCBX compatibility, and traffic-class configuration in network devices.

## Risks
Enum numbering and nested attribute layout are ABI-sensitive. Many arrays are fixed at eight priorities/traffic classes, so validation must reject overrun assumptions. IEEE and CEE selectors use different semantics for similar APP structures.

## Test/Build Signals
Build signals include netlink tools compiling with max attribute constants. Runtime signals include successful get/set of ETS, PFC, APP, DCBX mode, buffer, and QCN data, plus correct nested attribute validation and hardware capability reporting.
