# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_acl.h

## Purpose
`prestera_acl.h` defines the public ACL API, match/action model, keymask layout, PCL ID encoding, rule/ruleset objects, and function prototypes used by Prestera flow offload code.

## Important APIs/Data Structures
Important definitions include PCL ID masks and `PRESTERA_ACL_PCL_ID_MAKE()`, match setters, `enum prestera_acl_match_type`, `enum prestera_acl_rule_action`, `prestera_acl_match`, action structs for jump/police/count, `prestera_acl_rule_entry_key`, `prestera_acl_hw_action_info`, `prestera_acl_rule_entry_arg`, `prestera_acl_rule`, and `prestera_acl_iface`. The header declares ACL init/fini, rule lifecycle, rule-entry lifecycle, ruleset lifecycle/offload/bind helpers, vTCAM ID helpers, and chain-to-counter-client mapping.

## Control Flow
There is no implementation flow in the header. It defines the data contract used by flow parsing code to fill flat rule arguments and by ACL implementation code to resolve those arguments into hardware objects.

## Dependencies
It depends on Linux integer types and `prestera_counter.h` for counter block references. It forward-declares switch, ACL, flow block, and rule-entry types.

## Integration Points
`prestera_acl.c` implements the API. Flow/flower code uses the match and action structures to construct rules. Counter support integrates through count actions and statistics APIs. Hardware ACL calls consume the generated key, mask, and action arrays.

## Risks
PCL ID bit partitioning limits user ID and chain encoding. The `rule_match_set*` macros copy by match type index, so type/value size mismatches can corrupt adjacent match slots. `prestera_acl_rule_entry_arg` is documented as a flat argument structure; adding pointer-owned state would complicate construction and cleanup.

## Test/Build Signals
Build signals include successful compilation of ACL, flow, and counter users with matching prototypes. Runtime signals include correct flower key translation, chain jumps via PCL ID, count action stats, police action setup, and vTCAM rules matching expected traffic.
