# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/qos.c

## Purpose
`qos.c` implements HTB qdisc offload for OcteonTX2/CN10K transmit scheduling. It maintains a software QoS tree and mirrors it into NIX transmit scheduler queues, shaping registers, SMQ mappings, queue allocation, and netdev transmit queue counts.

## Important APIs/Data Structures
The main exported functions are `otx2_setup_tc_htb()`, `otx2_get_txq_by_classid()`, `otx2_clean_qos_queues()`, and `otx2_qos_config_txschq()`. The file operates on `struct otx2_qos`, `struct otx2_qos_node`, and `struct otx2_qos_cfg`, using class IDs, priorities, DWRR/static scheduling state, TXSCH levels, scheduler queue IDs, and QoS send queue mappings.

## Control Flow
`otx2_setup_tc_htb()` dispatches HTB commands. Root creation allocates the root node and its TXSCH resources, then publishes `maj_id` and default class. Leaf allocation validates priority/quantum, finds a parent, determines static versus DWRR scheduling, allocates a QoS queue ID and software leaf, builds a new TXSCH config, pushes it to hardware, and updates netdev queue counts. Leaf-to-inner converts an existing leaf into an inner node and reuses its queue ID for a new child. Leaf delete and delete-last disable SQs, destroy nodes, update parent priority accounting, compact queue IDs, reset qdiscs when a queue moves, and rebuild scheduler mappings.

## Dependencies
The file depends on Linux netdev/TC HTB interfaces, mailbox configuration helpers, NIX TX scheduler constants, CN10K rate/weight behavior, `qos.h`, and common NIC resource helpers. It also coordinates with `qos_sq.c` for QoS SQ enable/disable.

## Integration Points
`otx2_tc.c` routes `TC_SETUP_QDISC_HTB` here. Queue selection code outside this file reads `qos.maj_id`, `defcls`, and `qid_to_sqmap` to map packets to hardware queues. `qos_sq.c` allocates the backing send queues. Hardware state is pushed through mailbox TXSCH allocation/configuration and direct register address calculations for shaping.

## Risks
The software tree and hardware scheduler topology must remain synchronized through partial failures. Error rollback restores old TXSCH configs in several paths and can leave queues unusable if restore fails. DWRR policy allows only one DWRR priority group per parent, and quantum validation differs between platforms. Queue compaction on delete changes qdisc-to-SQ mapping and must reset old qdisc state to avoid stale packets.

## Test/Build Signals
Build signals include TC HTB symbols and NIX scheduler constants resolving. Runtime signals include successful `tc qdisc add ... htb offload`, leaf queue allocation with returned qids, expected `ndo_select_queue` behavior, hardware shaping/priority effects, successful qdisc deletion, no stuck SQs after class removal, and clean root rebuild after interface open.
