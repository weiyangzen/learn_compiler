# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_rxnfc.c

## Purpose
`tsnep_rxnfc.c` implements ethtool RX network flow classification for TSNEP. The supported rule type is EtherType matching that assigns packets to RX queues through hardware RX assignment registers.

## Important APIs/Data Structures
- `struct tsnep_rxnfc_rule` instances are stored in `adapter->rxnfc_rules`, ordered by location.
- `tsnep_rxnfc_get_rule()`, `tsnep_rxnfc_get_all()`, `tsnep_rxnfc_add_rule()`, and `tsnep_rxnfc_del_rule()` are the externally used rule-management functions.
- `tsnep_enable_rule()` writes EtherType and queue assignment registers, enabling only after programming data.
- `tsnep_disable_rule()` clears a hardware assignment slot.
- `adapter->rxnfc_lock`, `rxnfc_count`, and `rxnfc_max` protect and describe rule state.

## Control Flow
Initialization clears all hardware rule slots. Rule add validates that the flow spec is an `ETHER_FLOW` with only a full EtherType mask, validates queue and location, allocates a rule, finds a free location for `RX_CLS_LOC_ANY`, rejects duplicate filters at different locations, replaces any existing rule at the same location, then writes hardware and inserts into the sorted list. Gets and list operations walk the rule list under the mutex. Delete looks up by location, disables hardware, removes the list node, and frees the rule. Cleanup flushes all rules.

## Dependencies
- Linux ethtool RXNFC `ethtool_rxnfc` and `ethtool_rx_flow_spec` interfaces.
- TSNEP RX assignment hardware registers and queue bit masks.
- `tsnep_main.c` initializes the list and lock before calling `tsnep_rxnfc_init()`.

## Integration Points
- The TSNEP ethtool operations file calls these functions for RX classification commands.
- Hardware queue assignment affects the RX queues created and enabled by `tsnep_main.c`.
- Probe sets `adapter->rxnfc_max` to the number of EtherType assignment slots.

## Risks
- Only EtherType matching is supported; source/destination MAC masks or other flow types return `-EOPNOTSUPP`.
- Queue validation is against hardware field width, not necessarily the current number of enabled RX queues.
- Duplicate detection compares only the internal filter, so replacement by location is allowed but duplicate filters elsewhere are rejected.
- Cleanup must run before adapter memory disappears because list nodes are heap allocated.

## Test/Build Signals
- Exercise with `ethtool -N` and `ethtool -n` using EtherType rules, explicit locations, `RX_CLS_LOC_ANY`, deletion, and list-all queries.
- Verify unsupported flow specs fail cleanly and duplicate filters return `-EEXIST`.
- Runtime validation should include traffic steering to valid RX queues and cleanup on driver remove.
