# Research: sources/linux/drivers/s390/net/qeth_l2.h

## Purpose
This header defines the public interface shared between qeth L2 implementation and L2 sysfs support. It declares L2 attribute groups, bridgeport control helpers, VNIC characteristic helpers, and the MAC cache element used by L2 receive-mode synchronization.

## Important APIs/Data Structures
- `qeth_l2_attr_groups[]` provides the L2-specific sysfs groups.
- Bridgeport APIs include `qeth_bridgeport_query_ports()`, `qeth_bridgeport_setrole()`, `qeth_bridgeport_an_set()`, `qeth_bridgeport_allowed()`, and `qeth_bridgeport_is_in_use()`.
- VNIC characteristic APIs include `qeth_l2_vnicc_set_state()`, `qeth_l2_vnicc_get_state()`, `qeth_l2_vnicc_set_timeout()`, and `qeth_l2_vnicc_get_timeout()`.
- `struct qeth_mac` stores a MAC address, dispatch flag, and hash node for cached L2 MAC programming.

## Control Flow
The header itself has no runtime control flow, but it defines the contracts used by `qeth_l2_sys.c` to translate sysfs operations into L2 hardware operations implemented in `qeth_l2_main.c`. The inline `qeth_bridgeport_is_in_use()` checks whether any bridgeport role, reflect-promisc mode, or host-notification mode is active.

## Dependencies
The header depends on `qeth_core.h` for `struct qeth_card`, bridgeport role/state enums, VNIC constants, and core qeth data structures. It also relies on Ethernet address sizing and hlist support through included qeth core context.

## Integration Points
The header is the interface boundary between L2 sysfs and the L2 discipline implementation. It is also used by code that needs to decide whether bridgeport mode blocks VNIC characteristics or other L2 features.

## Risks
Because this header exposes helper prototypes rather than hiding implementation details, changes to bridgeport or VNIC behavior must keep sysfs callers and L2 implementation synchronized. The inline bridgeport-in-use predicate is policy-bearing; missing a newly added bridgeport option would allow mutually exclusive features to be enabled together.

## Test/Build Signals
Build validation comes from successful compilation of `qeth_l2_main.c` and `qeth_l2_sys.c` against these declarations. Runtime signals are indirect: bridgeport sysfs attributes should call the bridgeport helpers, VNIC attributes should call the VNIC helpers, and mutual exclusion checks should return busy or not-available states consistently.
