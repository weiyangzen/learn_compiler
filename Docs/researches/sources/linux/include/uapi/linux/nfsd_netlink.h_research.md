# Research: sources/linux/include/uapi/linux/nfsd_netlink.h

## Purpose
This UAPI header exposes the generic netlink contract for the kernel NFS server family named `nfsd`. It is generated from `Documentation/netlink/specs/nfsd.yaml` by the YNL generator, so its role is to provide stable numeric command and attribute identifiers for user space tools that configure or inspect NFSD state through netlink.

## Important APIs/data structures
The primary API surface is symbolic constants and enumerations, not C structs:

- `NFSD_FAMILY_NAME` and `NFSD_FAMILY_VERSION` identify the generic netlink family and ABI version.
- `NFSD_A_RPC_STATUS_*` describes attributes returned by RPC status queries, including XID, protocol/program/version/procedure fields, service time, IPv4 and IPv6 source/destination addresses, source/destination ports, and compound operations.
- `NFSD_A_SERVER_*`, `NFSD_A_VERSION_*`, `NFSD_A_SERVER_PROTO_*`, `NFSD_A_SOCK_*`, `NFSD_A_SERVER_SOCK_*`, and `NFSD_A_POOL_MODE_*` define nested attribute namespaces for server thread settings, NFS protocol versions, listener sockets, and pool mode state.
- `NFSD_CMD_*` defines the command ids: RPC status get, thread set/get, version set/get, listener set/get, and pool mode set/get.

Each attribute group follows the common netlink pattern of a one-based first real attribute, an internal `__..._MAX` sentinel, and a public `..._MAX` equal to the highest valid attribute id.

## Control flow
There is no executable control flow in this header. Runtime flow is implied by the command enumeration: user space opens the `nfsd` generic netlink family, sends one of the `NFSD_CMD_*` commands, and supplies or receives attributes from the matching `NFSD_A_*` namespace. Set commands provide configuration attributes, while get commands return current state in netlink replies.

## Dependencies
The file is self-contained and includes no other headers. It depends externally on the Linux generic netlink ABI conventions and on the generated YAML specification named in the comment. Consumers must use netlink libraries or raw generic netlink message construction that understand family name/version lookup and attribute ids.

## Integration points
The integration point is the NFSD generic netlink family in the kernel. User space NFSD management utilities can replace or supplement procfs/sysfs style controls by using `NFSD_CMD_THREADS_*`, `NFSD_CMD_VERSION_*`, `NFSD_CMD_LISTENER_*`, and `NFSD_CMD_POOL_MODE_*`. Monitoring tools can use `NFSD_CMD_RPC_STATUS_GET` to inspect active or recent RPC request status.

Because the header is generated, kernel changes should be made in the YAML specification and regenerated with `tools/net/ynl/ynl-regen.sh`, rather than editing this file directly.

## Risks
The primary ABI risk is numeric drift: changing enum order or hand-editing generated values would break existing user space. Another risk is mismatching command ids with the wrong attribute namespace, since the header itself does not encode policies, types, or nesting rules. Address attributes are split between IPv4 and IPv6 fields, so consumers must handle absent or alternative address attributes correctly.

## Test/build signals
Build signals are simple UAPI compile checks: this header should compile in user space without kernel-only dependencies, and generated constants should match the YNL spec. Runtime validation requires generic netlink tests or NFSD tooling that exercise each command and confirm accepted attributes, rejected malformed messages, and stable family version reporting.
