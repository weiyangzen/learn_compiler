# Research: sources/linux/fs/nfsd/netlink.c

## Purpose
`netlink.c` is generated YNL generic-netlink glue for NFSD administrative and status commands described by `Documentation/netlink/specs/nfsd.yaml`.

## Important APIs/Data Structures
- `nfsd_sock_nl_policy` validates nested listener socket attributes.
- `nfsd_version_nl_policy` validates protocol version records.
- Static per-command policies validate thread/server, version-set, listener-set, and pool-mode-set requests.
- `nfsd_nl_ops` maps NFSD netlink commands to implementation callbacks such as `nfsd_nl_threads_set_doit()` and `nfsd_nl_rpc_status_get_dumpit()`.
- `nfsd_nl_family` declares the family name, version, namespace support, parallel operation support, module owner, and split operation table.

## Control Flow
Generic netlink dispatch validates incoming attributes against the command policy, checks command capability flags such as admin permission, then invokes the handler declared in `netlink.h`. Dump commands use `.dumpit`; ordinary commands use `.doit`.

## Dependencies
- Generic netlink and netlink attribute policy APIs.
- UAPI definitions from `<uapi/linux/nfsd_netlink.h>`.
- Handler implementations declared in `netlink.h` and defined elsewhere in NFSD.

## Integration Points
- User-space NFSD management tools communicate through this family for RPC status, thread count, protocol versions, listeners, and pool mode.
- `netnsok = true` means operations apply in the caller's network namespace.
- The source and header are regenerated from the YAML spec rather than manually maintained.

## Risks
- Manual edits are not durable and can diverge from the YAML spec.
- Policy maxattr bounds must match UAPI enum maxima; mismatches cause rejected or under-validated requests.
- `parallel_ops = true` requires handler implementations to be internally synchronized.

## Test/Build Signals
- Regeneration via `tools/net/ynl/ynl-regen.sh` should produce stable output.
- Build failures indicate handler signature or UAPI drift.
- Runtime tests should use YNL or netlink clients for every command, including admin-permission failures and malformed attributes.
