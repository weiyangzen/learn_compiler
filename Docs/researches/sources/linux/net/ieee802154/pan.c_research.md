# Research: sources/linux/net/ieee802154/pan.c

## Purpose

`pan.c` provides cfg802154 PAN association helper functions. It checks parent/child association state, finds matching associated devices by extended address, allocates free short addresses, and updates a WPAN device's maximum association limit.

## Important APIs and Data Structures

- `cfg802154_device_is_associated()` reports whether a WPAN device has a parent or children.
- `cfg802154_device_is_parent()` checks whether a target extended address matches the parent.
- `cfg802154_device_is_child()` returns a matching child `ieee802154_pan_device`.
- `cfg802154_get_free_short_addr()` randomly chooses a short address not reserved and not already used by self, parent, or children.
- `cfg802154_set_max_associations()` updates `wpan_dev->max_associations`.

## Control Flow

Association checks take or require `wpan_dev->association_lock`. Parent and child matching rejects null pointers and short-address targets, then compares extended addresses. Short-address allocation loops until it generates an address that is not broadcast, unspecified, the device's own short address, the parent short address, or a child short address.

## Dependencies

The file depends on cfg802154 public types, AF IEEE 802.15.4 address constants, kernel random bytes, list iteration, and mutex-protected `wpan_dev` association state initialized in `core.c`.

## Integration Points

`core.c` initializes and frees `wpan_dev` association structures. `nl802154.c` uses association helpers for association, disassociation, max association limits, and listing peer information. The helpers are exported for use by drivers or other cfg802154 code.

## Risks

`cfg802154_get_free_short_addr()` contains a loop that should normally terminate quickly but depends on random generation and current association set. The child-loop `continue` only advances the list iteration, so maintainers should verify collision handling if this logic is changed. Parent/child matching only supports extended address targets as documented.

## Test and Build Signals

Build signals include exported GPL symbols resolving for cfg802154 users. Runtime signals include correct association-state reporting, lockdep assertions for helpers requiring `association_lock`, no duplicate short address assignment among active peers, and successful updates to maximum association counts.
