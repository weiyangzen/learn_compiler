# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpni.h

## Purpose
`dpni.h` is the public local interface for DPAA2 Network Interface Management Complex control. It declares DPNI wrapper functions and the semantic structures/enums used to configure queues, pools, errors, layouts, link state, filters, distribution, QoS, congestion, taildrop, statistics, offloads, shaping, and PTP single-step behavior.

## Important APIs and Data Structures
- Limits and special IDs include `DPNI_MAX_TC`, `DPNI_MAX_DPBP`, `DPNI_ALL_TCS`, `DPNI_ALL_TC_FLOWS`, and `DPNI_NEW_FLOW_ID`.
- Option bits describe object capabilities such as TX frame release, MAC filter absence, policing, shared congestion/flow steering, key masking, and no-flow-steering mode.
- Lifecycle and IRQ APIs manage open/close, enable/disable, reset, link/endpoint events, IRQ masks, status, and clearing.
- `struct dpni_attr` describes object capabilities including queue counts, traffic classes, MAC filter capacity, VLAN filters, QoS entries, FS entries, and options.
- Error handling uses `DPNI_ERROR_*`, `enum dpni_error_action`, and `struct dpni_error_cfg`.
- Buffering APIs use `struct dpni_pools_cfg`, `struct dpni_buffer_layout`, queue types, and layout option bits.
- Link/MAC/VLAN APIs use `struct dpni_link_cfg`, `struct dpni_link_state`, link option bits, MAC address functions, promiscuous controls, and VLAN filter/add/remove functions.
- Distribution and classification types include `enum dpni_dist_mode`, `enum dpni_fs_miss_action`, `struct dpni_fs_tbl_cfg`, `struct dpni_rx_tc_dist_cfg`, `struct dpni_rx_dist_cfg`, `struct dpni_qos_tbl_cfg`, `struct dpni_rule_cfg`, and `struct dpni_fs_action_cfg`.
- Queueing and flow-control structures include `enum dpni_dest`, `struct dpni_queue`, `struct dpni_queue_id`, queue option bits, congestion units/points, `struct dpni_dest_cfg`, `struct dpni_congestion_notification_cfg`, and `struct dpni_taildrop`.
- Statistics and shaping include `DPNI_STATISTICS_CNT`, `union dpni_statistics`, `struct dpni_tx_shaping_cfg`, and PTP single-step config types.

## Control Flow
- The header has declarations only; `dpni.c` implements command execution.
- Typical driver flow opens a DPNI, queries attributes/API version, configures pools and buffer layouts, sets queue destinations and distribution, configures link/MAC/VLAN/offloads, enables the object, services IRQ/statistics, and closes on teardown.
- Key configuration flow builds a `dpkg_profile_cfg`, serializes it with `dpni_prepare_key_cfg()`, maps the resulting buffer, and passes its IOVA to RX distribution/QoS/FS functions.

## Dependencies
- Includes local `dpkg.h` because DPNI distribution and key-preparation APIs directly expose DPKG profiles.
- Forward-declares `struct fsl_mc_io` to avoid requiring all callers to include MC transport details.
- Requires standard kernel integer and bit macro context from including compilation units.
- Coupled to `dpni-cmd.h` for command layout and `dpni.c` for implementation.

## Integration Points
- Primary interface consumed by the DPAA2 Ethernet driver for MC-level network-interface setup and runtime control.
- RSS/flow steering/QoS code integrates through DPKG profiles and rule/action structures.
- NAPI/DPIO queue setup uses queue destination and user context fields to route hardware traffic to software channels.
- Ettool/netdev features map to offload, statistics, link, MAC filter, VLAN filter, shaping, and timestamp controls.

## Risks
- Many enums and constants are firmware ABI-facing; changing numeric values or structure semantics breaks command compatibility.
- Several structures contain option masks where fields are valid only if the corresponding option bit is set; callers must keep those masks accurate.
- Queue and distribution configuration exposes broad hardware capability but not all combinations are valid on every firmware/object configuration.
- DMA IOVA parameters in rule, key, and congestion APIs are represented as integers, so type checking cannot catch unmapped or undersized buffers.
- The API exposes version query but does not by itself prevent callers from invoking commands unsupported by older firmware.

## Test/Build Signals
- Compile tests should include this header from DPNI users and ensure all declared functions are implemented in `dpni.c`.
- ABI/regression tests should assert important enum/constant numeric values, especially options, error bits, queue types, destination types, and special flow IDs.
- Runtime tests should configure a DPNI through the full lifecycle: pools, layouts, queues, distribution, link, MAC/VLAN filters, QoS/FS, congestion/taildrop, statistics, shaping, offloads, and PTP single-step.
