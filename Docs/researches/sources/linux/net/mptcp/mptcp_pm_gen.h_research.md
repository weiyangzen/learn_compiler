# Research: sources/linux/net/mptcp/mptcp_pm_gen.h

## Purpose

`mptcp_pm_gen.h` is the generated header for MPTCP path-manager generic-netlink support. It declares generated policies, the ops table, and the handler prototypes required by the generated operation table.

## Important APIs/Data Structures

- Extern declarations for all command-specific `struct nla_policy` arrays.
- `extern const struct genl_ops mptcp_pm_nl_ops[11]`.
- Handler prototypes for endpoint add/delete/get/dump/flush, limit set/get, flag set, userspace announce/remove, and subflow create/destroy commands.

## Control Flow

The header has no runtime control flow. It lets the generated C file expose policies/ops and lets implementation files provide matching handler definitions. Include guards prevent duplicate declarations.

## Dependencies

The header depends on generic-netlink headers and `uapi/linux/mptcp_pm.h` for command and attribute constants. It is generated from `Documentation/netlink/specs/mptcp_pm.yaml`.

## Integration Points

`mptcp_pm_gen.c` defines the declared policies and ops. `pm_kernel.c` includes this header for policy/handler integration. The broader MPTCP generic-netlink family references `mptcp_pm_nl_ops` when registering path-manager commands.

## Risks

Prototype drift between this generated header and implementation files breaks builds. Manual edits are unsafe because regeneration should be authoritative. Array dimensions are tied to UAPI max attribute constants; mismatches can cause validation gaps or compiler errors.

## Test/Build Signals

Build signals include clean compilation of `mptcp_pm_gen.c` and handler implementation files. Regeneration from the YAML spec should produce the same declarations when no UAPI changes are intended.
