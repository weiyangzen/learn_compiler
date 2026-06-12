# Research: sources/linux/net/sched/em_canid.c

## Purpose
`em_canid.c` implements a TC extended match (`TCF_EM_CANID`) for matching CAN frames by CAN identifier. It supports both standard frame format (SFF, 11-bit IDs) and extended frame format (EFF, 29-bit IDs).

## Important APIs and Data Structures
- `em_canid_ops` registers the ematch kind with `tcf_em_register()`.
- `struct canid_match` stores a bitmap for all SFF IDs, counts for raw/SFF/EFF rules, and a flexible array of original `struct can_filter` rules.
- `EM_CAN_RULES_MAX` caps the number of configured CAN filters at 500.
- `em_canid_sff_match_add()` expands SFF masks into the bitmap for fast lookup.

## Control Flow
`em_canid_change()` validates that user data is nonempty, aligned to `struct can_filter`, and within the rule cap. It allocates one private object, copies EFF rules first into `rules_raw`, then SFF rules, building the SFF bitmap as it goes. `em_canid_match()` first pulls a full CAN frame, extracts `can_id` from skb data, and chooses the path by `CAN_EFF_FLAG`. EFF frames scan the raw EFF rules and compare `(rule_id ^ can_id) & mask`; SFF frames mask to 11 bits and test the bitmap. Dump returns the original raw rule list to user space.

## Dependencies
The module depends on CAN frame definitions, skb pull safety, bitmap helpers, TC ematch registration, and netlink no-header dump helpers.

## Integration Points
It plugs into the generic ematch tree engine in `ematch.c`, so classifiers that support ematches can use CAN-ID predicates as part of boolean expressions. User space passes raw `struct can_filter` arrays as ematch data.

## Risks
The skb must contain at least `CAN_MTU`; otherwise matching returns false. SFF expansion can touch all 2048 SFF IDs per broad mask, though the configured rule count is capped. The code intentionally separates SFF and EFF interpretations of the same numeric ID, requiring two rules for mixed SFF/EFF matching.

## Test/Build Signals
Build signal is registration of `TCF_EM_CANID`. Runtime tests should cover invalid payload sizes, too many rules, exact SFF match, broad SFF mask expansion, EFF masked matching, non-CAN-short skb rejection, dump round trip, and use inside compound ematch expressions.
