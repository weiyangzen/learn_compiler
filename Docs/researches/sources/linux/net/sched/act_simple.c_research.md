# Research: sources/linux/net/sched/act_simple.c

## Purpose
`act_simple.c` is a demonstration tc action that stores a short string and logs that string with the packet count whenever the action runs. It is primarily an example of the tc action lifecycle rather than a packet mutation feature.

## Important APIs/Data Structures
The action is registered as `act_simp_ops`, kind `simple`, ID `TCA_ID_SIMP`. It reuses `struct tcf_defact`, whose `tcfd_defdata` points to a `SIMP_MAX_DATA` string buffer. Netlink configuration uses `TCA_DEF_PARMS` and `TCA_DEF_DATA`.

Important functions include `tcf_simp_init()`, `alloc_defdata()`, `reset_policy()`, `tcf_simp_act()`, `tcf_simp_dump()`, and `tcf_simp_release()`.

## Control Flow
Initialization parses parameters and required string data, allocates or replaces the action through IDR helpers, validates the control action, allocates the string buffer for new actions, and updates the stored string for replacements. Runtime processing locks the action, updates lastuse and basic stats, logs `simple: <string>_<packet_count>`, unlocks, and returns the configured tc action.

## Dependencies
The file depends on tc action core APIs, netlink string parsing, skb stats helpers, per-network action registration, and kernel logging. It does not inspect packet headers or interact with offload.

## Integration Points
User space configures it through the `simple` action kind. It integrates with tc action dumps by returning `TCA_DEF_PARMS`, `TCA_DEF_DATA`, and timing metadata. It registers pernet action state like other tc actions.

## Risks
The action logs on every packet, which can be noisy and expensive under traffic. The data buffer is fixed at 32 bytes and rewritten in place under lock on replacement. This file uses legacy locked `tcf_bstats` rather than per-CPU stats, matching its example nature but differing from many production actions.

## Test/Build Signals
Build signals include module registration and the `Simple TC action Loaded` info message on load. Runtime tests should cover missing data rejection, create and replace behavior, string truncation to `SIMP_MAX_DATA`, dump round-trip, cleanup freeing `tcfd_defdata`, and packet logging/stat increments.
