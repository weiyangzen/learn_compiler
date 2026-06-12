# Research: sources/linux/include/uapi/linux/sock_diag.h

## Purpose
`sock_diag.h` defines the generic socket diagnostics netlink ABI entry points. It provides request and message identifiers used to inspect or destroy sockets by protocol family.

## Important APIs/Data Structures
Message types include `SOCK_DIAG_BY_FAMILY` and `SOCK_DESTROY`. `struct sock_diag_req` carries the address family to query. Enums define memory-info attribute identifiers, netlink multicast groups, and BPF socket local-storage request/reply attribute nesting and maximum values.

## Control Flow
Userspace sends a sock_diag netlink request with a family-specific payload. The kernel dispatches the request to the corresponding protocol diagnostic handler, returns socket dump messages, and may destroy sockets for authorized `SOCK_DESTROY` requests. Optional attributes request extra memory or BPF storage information.

## Dependencies
The header depends on Linux fixed-width types and netlink conventions. Family-specific diagnostics are defined in companion headers such as inet, unix, packet, netlink, and SMC diagnostic UAPIs.

## Integration Points
Integration points include `ss`, network monitoring agents, socket cleanup tools, BPF local storage diagnostics, and protocol-specific diag handlers.

## Risks
Socket dumps race with socket lifecycle changes. Destroy operations are privileged and security-sensitive. Nested BPF storage attributes require strict validation to avoid confusing family-specific parsers or leaking data.

## Test/Build Signals
Signals include sock_diag netlink selftests, `ss` compatibility, family dispatch tests, socket destroy permission tests, BPF storage request/reply parsing tests, and malformed message fuzzing.

