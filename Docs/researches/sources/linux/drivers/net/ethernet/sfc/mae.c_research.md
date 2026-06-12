# Research: sources/linux/drivers/net/ethernet/sfc/mae.c

## Purpose
Implements the EF100 Match-Action Engine firmware interface. It translates TC offload concepts into MCDI operations for m-ports, counter streams, capability discovery, encapsulation metadata, pedit MAC entries, action sets and lists, outer/action rules, LHS rules, conntrack table rows, and MAE lifecycle state.

## Important APIs/data structures
- M-port APIs: `efx_mae_allocate_mport()`, `efx_mae_free_mport()`, selector builders, firmware lookup, rhashtable lookup, journal enumeration, and `efx_mae_lookup_mport()` by VF index.
- Counter APIs: `efx_mae_start_counters()`, `efx_mae_stop_counters()`, `efx_mae_counters_grant_credits()`, `efx_mae_allocate_counter()`, and `efx_mae_free_counter()`.
- Capability/table APIs: `efx_mae_get_tables()`, `efx_mae_free_tables()`, `efx_mae_get_caps()`, match-capability checks for action rules, LHS outer rules, and encapsulation matches.
- Resource APIs: `efx_mae_allocate_encap_md()`, `efx_mae_update_encap_md()`, `efx_mae_free_encap_md()`, `efx_mae_allocate_pedit_mac()`, `efx_mae_free_pedit_mac()`, `efx_mae_alloc_action_set()`, and action-set-list allocation/free.
- Rule/table APIs: encap-match registration, LHS rule insertion/removal, conntrack insertion/removal, action rule insert/update/delete.
- Local helpers classify masks, populate firmware match criteria, populate variable firmware table rows, and distinguish action-set IDs from action-set-list IDs by high bit.

## Control flow
Initialization requires NIC data to have an m-port, allocates `struct efx_mae`, initializes the m-port rhashtable, and stores it on `efx`. M-port enumeration repeatedly reads the firmware m-port journal until the MORE flag clears, parses each descriptor by type, records local MAE interface information when the NIC's own m-port is seen, and inserts descriptors into the rhashtable.

Counter streaming starts by binding a queue ID, MTU-sized counter packet size, and AR/CT/OR counter type mask. If firmware reports credit-based streaming, the RX queue starts granting credits from workqueue context based on notified descriptors. Stopping requests stream drain generation counts, waits for TC counter state to observe those generations, and then clears drain mode.

Capability setup queries basic MAE caps and per-field support arrays for Action Rules and Outer Rules. Match validation classifies masks as all-zero, all-one, prefix, or arbitrary, compares them to firmware field-support classes, and reports failures through netlink extack. LHS validation maps regular match fields to encapsulated outer-rule fields and rejects unsupported conntrack/encap state.

Resource allocation flows are MCDI request/response wrappers with strict output-length checks and ID validation. Encapsulation headers and pedit MACs allocate firmware IDs. Action sets combine VLAN edits, decap/encap, NAT, TTL decrement, counters, MAC edit IDs, and delivery m-port. Multiple action sets may be wrapped in an action-set-list; single-action lists reuse the action-set ID directly.

Rule insertion populates firmware match structures from `struct efx_tc_match`, then inserts action rules with either AS or ASL response IDs. Encap matches and LHS outer rules use the Outer Rule table and the encap field-pair layout. Conntrack insertion discovers table field descriptors, hooks key/response indices, populates big-endian values into little-endian firmware rows, and uses generic TABLE_INSERT/TABLE_DELETE MCDI commands.

## Dependencies
- Firmware/MCDI layers: `mcdi.h`, `mcdi_pcol.h`, `mcdi_pcol_mae.h`, and many `MC_CMD_MAE_*`/`MC_CMD_TABLE_*` definitions.
- EF100 NIC state from `ef100_nic.h`, especially own m-port and local interface tracking.
- TC structures from `tc.h`, `tc_encap_actions.h`, and `tc_conntrack.h`.
- Linux rhashtable, RCU synchronization, workqueues, wait queues, extack, byte-order helpers, and allocation APIs.

## Integration points
- TC flower and action offload code call MAE allocation and rule APIs to program firmware.
- RX queues integrate with counter streaming and credit-grant work.
- Devlink-facing m-port descriptions are stored with `struct mae_mport_desc`.
- Encapsulation and conntrack offload depend on MAE capability validation before hardware programming.
- Firmware resource IDs stored in TC objects are later used for update/free/delete paths.

## Risks
- Firmware ID consistency is critical. Many free paths warn if firmware reports a different freed ID, because driver and firmware resource inventories would diverge.
- `efx_mae_register_encap_match()` appears to set `MAE_ENC_FIELD_PAIRS_ENC_L4_DPORT_BE` twice, first from `udp_dport` and then from `udp_sport`; based on naming, the second write likely intended the source-port field. This is a notable code risk in the reviewed file.
- M-port enumeration treats most later failures as allocation failures and stops processing; partial enumeration may leave incomplete lookup state.
- Conntrack table population depends on firmware table descriptors matching expected field IDs, widths, schemes, and byte ordering.
- Counter stream stop can wait up to 2500 ms and only warns if generations do not drain, leaving firmware health uncertain.
- `efx_fini_mae()` frees `struct efx_mae` directly; callers must ensure rhashtable contents have already been removed.

## Test/build signals
- Build depends on MCDI protocol definitions, TC offload structs, IPv6 conditional fields, and rhashtable APIs.
- Runtime diagnostics include PCI info for unsupported conntrack tables/hooks, netif logs for counter streaming flags and drain failures, extack messages for unsupported masks, and WARNs on firmware ID mismatches.
- Functional validation should cover capability rejection, AR/OR insertion/removal, AS/ASL single versus multi-action behavior, counter stream drain/credits, m-port lookup, encap match programming, and conntrack table row insert/delete.
