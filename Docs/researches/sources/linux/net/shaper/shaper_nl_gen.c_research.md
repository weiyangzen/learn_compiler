# Research: sources/linux/net/shaper/shaper_nl_gen.c

## Purpose
`shaper_nl_gen.c` is generated YNL kernel glue for the `net_shaper` generic-netlink family. It defines attribute policies, split operation tables, and the family object that dispatches netlink commands to the handwritten handlers in `shaper.c`.

## Important APIs/Data Structures
Important exported objects are `net_shaper_handle_nl_policy`, `net_shaper_leaf_info_nl_policy`, and `net_shaper_nl_family`. Static policy arrays validate GET, SET, DELETE, GROUP, and CAP_GET request forms. `net_shaper_nl_ops` maps commands to pre/do/post or start/dump/done callbacks.

## Control Flow
Generic netlink registration consumes `net_shaper_nl_family`. For each command, generic netlink validates attributes against the selected policy, invokes the generated split-op callback sequence, and then reaches the implementation functions declared in `shaper_nl_gen.h`. Read commands support both do and dump variants. Write commands require `GENL_ADMIN_PERM`. Capability commands have separate ifindex attribute names and support do/dump variants.

## Dependencies
The file depends on generated UAPI constants in `<uapi/linux/net_shaper.h>`, generic-netlink APIs, netlink policy helpers, and the handler prototypes from `shaper_nl_gen.h`. It is generated from `Documentation/netlink/specs/net_shaper.yaml`.

## Integration Points
`shaper.c` registers `net_shaper_nl_family` at subsystem init and implements the referenced callbacks. Userspace YNL or generic-netlink clients interact with this family name/version and command/attribute schema.

## Risks
Manual edits would be overwritten by regeneration. Policy maxattr values must match the highest attribute accepted by each command; mismatches can reject valid requests or expose unvalidated attributes. Generated UAPI and implementation parsing must remain synchronized.

## Test/Build Signals
Build should catch missing handler prototypes or UAPI constants. Netlink selftests should verify policy rejection for missing/invalid nested handles, admin permission on writes, do/dump behavior, and schema compatibility after regenerating from YAML.
