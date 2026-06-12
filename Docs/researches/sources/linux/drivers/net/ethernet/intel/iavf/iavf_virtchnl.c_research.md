# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_virtchnl.c

## Purpose
`iavf_virtchnl.c` implements the IAVF VF-to-PF virtchnl control plane. It sends AdminQ messages to request resources, configure queues, filters, VLAN/RSS/PTP/QoS/offloads, channels, and resets; it polls or handles PF replies; and it updates driver state after asynchronous completions and PF events.

## Important APIs/Data Structures
Key send/request APIs include `iavf_send_api_ver()`, `iavf_verify_api_ver()`, `iavf_send_vf_config_msg()`, `iavf_get_vf_config()`, `iavf_send_vf_offload_vlan_v2_msg()`, `iavf_get_vf_vlan_v2_caps()`, `iavf_send_vf_supported_rxdids_msg()`, `iavf_get_vf_supported_rxdids()`, `iavf_send_vf_ptp_caps_msg()`, `iavf_get_vf_ptp_caps()`, queue control (`iavf_configure_queues()`, `iavf_enable_queues()`, `iavf_disable_queues()`, `iavf_map_queues()`), MAC/VLAN/filter control, RSS control, QoS/channel control, PTP command sending, `iavf_request_reset()`, and `iavf_virtchnl_completion()`.

Important structures are virtchnl message types: version/resource/config structs, queue config/select/map structs, MAC and VLAN filter lists, RSS key/LUT/hashcfg/hfunc structs, VLAN v2 capability/settings structs, PTP caps/time structs, QoS quanta and queue bandwidth structs, TC/channel structs, cloud filter structs, FDIR add/delete structs, advanced RSS config structs, and PF event structures. Driver state centers on `struct iavf_adapter`, including `current_op`, `aq_required`, flags, lists, locks, queue/ring arrays, negotiated caps, link state, and wait queues.

## Control Flow
Most send functions follow a common pattern: reject or defer if `adapter->current_op` is not `VIRTCHNL_OP_UNKNOWN`, build a virtchnl message, clear the relevant `aq_required` bit, set `current_op`, call `iavf_send_pf_msg()`, then free temporary message memory. `iavf_send_pf_msg()` suppresses sends after PF comms failure, sends through `iavf_aq_send_msg_to_pf()`, logs status, and converts `enum iavf_status` to errno.

Early initialization can poll synchronously through `iavf_poll_virtchnl_msg()`, which drains AdminQ events until a target opcode arrives, handles reset-impending events specially, and converts virtchnl return codes. Resource acquisition validates PF-provided queue counts and parses hardware config. Queue configuration builds per-queue Tx/Rx DMA and descriptor metadata and adds PTP Rx timestamp flags when supported.

Filter/offload functions batch MAC/VLAN requests to fit `IAVF_MAX_AQ_BUF_SIZE`, update local filter states under locks, and support both VLAN v1 and VLAN v2 contracts. RSS, cloud filter, FDIR, advanced RSS, QoS, quanta, bandwidth, and channel functions each translate local state into the matching virtchnl message.

`iavf_virtchnl_completion()` handles PF events first, including link changes and reset impending. It then processes error completions by logging and rolling back local state, and processes success completions by updating stats, resources, MAC/VLAN/filter state, PTP caps/time, RSS/QoS state, queue enable/disable state, and `current_op`. The PTP `GET_TIME` completion updates cached PHC time and wakes PTP waiters.

## Dependencies
The file includes `<linux/net/intel/libie/rx.h>`, `iavf.h`, `iavf_ptp.h`, and `iavf_prototype.h`. It depends on AdminQ helpers (`iavf_aq_send_msg_to_pf()`, `iavf_clean_arq_element()`), status translators, virtchnl structures/opcodes/status conversion, driver feature macros such as `VLAN_ALLOWED()`, `VLAN_V2_ALLOWED()`, `IAVF_RXDID_ALLOWED()`, `IAVF_PTP_ALLOWED()`, `ADV_LINK_SUPPORT()`, and kernel networking/list/locking/memory helpers.

## Integration Points
The watchdog/admin queue work loop uses `aq_required` bits to call these send functions. Initialization and reset flows call resource, capability, queue, and filter functions. `iavf_txrx.c` consumes queue descriptor configuration results, VLAN tag-location decisions, PTP ring setup, Rx descriptor IDs, and QoS shaper updates. `iavf_ptp.c` queues PTP commands that this file sends, and this file stores PTP caps/time used by PTP and Rx timestamp code. Netdev state is updated on link and queue completions.

## Risks
`current_op` serializes most virtchnl requests; missed completion handling can stall later operations. Many functions allocate variable-length messages; length calculations must honor AQ buffer limits and flexible-array sizing. Local filter state is updated optimistically before PF success, so error paths must roll back accurately. Completion handling accepts many opcodes and message formats; invalid `msglen` checks exist for some but not all paths. PTP time and capability handling depends on PF correctness and exact message sizes. Link-up events are ignored until the adapter is running to avoid queue-start races.

## Test/Build Signals
Build coverage should include VLAN v1/v2, PTP, QoS, FDIR, advanced RSS, SR-IOV queue features, and optional channel support paths. Runtime validation signals include successful VF resource negotiation, queue configure/enable/map cycles, MAC/VLAN add/delete state transitions, RSS key/LUT/hash changes, link event handling, stats refresh, reset recovery, PTP cap/time replies, QoS/quanta/bandwidth programming, and absence of stuck `current_op` warnings.
