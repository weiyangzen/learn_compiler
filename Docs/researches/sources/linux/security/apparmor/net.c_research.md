# Research: sources/linux/security/apparmor/net.c

## Purpose
`net.c` implements AppArmor network mediation for socket address family, socket type, protocol, socket-file permissions, AF_UNIX audit formatting, and optional secmark checks. It maps socket operations into policy DFA states and permission masks.

## Important APIs/Data Structures
- `aa_sfs_entry_network[]` and `aa_sfs_entry_networkv9[]` expose supported network features in AppArmor policyfs.
- `audit_net_cb()` logs address family, socket type, protocol, requested and denied masks, AF_UNIX addresses, and peer labels.
- `aa_do_perms()` applies profile modes and calls `aa_check_perms()` with network-specific audit behavior.
- `aa_match_to_prot()` matches the address-family/type/protocol triplet as big-endian 16-bit values in the policy DFA.
- `aa_profile_af_perm()`, `aa_af_perm()`, `aa_sk_perm()`, and `aa_sock_file_perm()` are the public permission paths.
- Under `CONFIG_NETWORK_SECMARK`, `apparmor_secmark_check()` and helpers match packet secids against profile secmark rules.

## Control Flow
`aa_af_perm()` creates audit data and iterates confined profiles. Each profile checks for network mediation, advances the policy DFA through family, type, and protocol, and then runs `aa_do_perms()`.

For socket objects, `aa_sk_perm()` obtains the current label in a critical section and delegates to `aa_label_sk_perm()`. That helper skips kernel sockets and unconfined labels, then evaluates each confined profile. `aa_sock_file_perm()` routes PF_UNIX sockets to AF_UNIX-specific mediation and other sockets through the generic socket path.

Secmark checks lazily convert configured AppArmor label strings into secids, apply allow or deny all-permission masks for matching secmarks, then audit with the same network callback.

## Dependencies
- AppArmor label, policy, audit, AF_UNIX, and secid helpers.
- Generated name tables `net_names.h` for address family and socket type audit names.
- Kernel socket data structures, `struct sock`, `struct socket`, and UNIX socket address helpers.
- Optional `CONFIG_NETWORK_SECMARK` support.

## Integration Points
- Invoked by AppArmor network LSM hooks and by file permission hooks when the file is a socket.
- Uses `aa_profile_af_sk_perm()` and `aa_unix_file_perm()` from adjacent AppArmor network modules.
- Secmark matching integrates with AppArmor secid allocation and label parsing.

## Risks
- Early permission matching must only stop when the current DFA state fully answers the request.
- The big-endian protocol encoding is an ABI detail shared with the policy compiler.
- AF_UNIX audit must handle pathname, abstract, missing, and peer addresses without reading invalid socket state.
- Lazy secmark label parsing occurs under atomic allocation constraints and can fail at enforcement time.

## Test/Build Signals
- Build variants should include AppArmor with and without `CONFIG_NETWORK_SECMARK`.
- Runtime audit records should show family, socket type, protocol, requested and denied masks, and AF_UNIX address fields.
- Tests should exercise create/connect/bind/listen/accept permissions, protocol-specific rules, socket-file permissions, and secmark wildcard versus label-specific rules.
