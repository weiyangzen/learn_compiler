# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_flow.h

## Purpose

This header defines the shared TC flow-block data structures used by Prestera flower and matchall offload code, and declares the port-level TC setup entry point.

## Important APIs and Data Structures

- `struct prestera_flow_block_binding` stores a bound Prestera port, list linkage, and SPAN identifier.
- `struct prestera_flow_block` stores:
  - `binding_list` for all ports sharing the kernel flow block.
  - `sw` and `net` context.
  - `ruleset_zero` for the primary ACL ruleset bound to ports.
  - `block_cb` for the kernel flow block callback object.
  - `template_list` for flower chain templates.
  - `mall` priority/bound state for matchall mirroring.
  - `rule_count` and `ingress` direction state.
- `prestera_flow_block_setup()` is the exported setup hook called by the netdev TC callback.

## Control Flow

The main driver passes TC setup requests to `prestera_flow_block_setup()`. Once a block exists, flower and matchall files receive a `struct prestera_flow_block *` from the block callback and use the fields in this header for ACL, template, binding, and mirroring decisions.

## Dependencies

The header includes `<net/flow_offload.h>` for TC flow block types. It forward declares Prestera port and switch types and references ACL rulesets and kernel flow callbacks by pointer.

## Integration Points

- Used by `prestera_flow.c` for block lifecycle and port binding.
- Used by `prestera_flower.c` for ACL ruleset/template operations.
- Used by `prestera_matchall.c` for matchall priority state and SPAN mirror binding.
- The `binding_list` entries bridge TC block state to SPAN operations.

## Risks

- The structure fields are shared across several implementation files, so changing layout or semantics affects flower, matchall, and flow binding together.
- `mall` stores only min/max priority and a single bound flag. It does not track individual matchall filters, which limits current matchall behavior.
- `ruleset_zero` is used as the indicator that a block has hardware ACL binding; any alternate binding model must update consumers.

## Test and Build Signals

- Build signal is successful inclusion by flow, flower, matchall, and main driver code.
- TC tests should confirm ingress and egress blocks store direction correctly.
- Multi-port block tests should confirm each binding keeps a distinct port and SPAN ID.
