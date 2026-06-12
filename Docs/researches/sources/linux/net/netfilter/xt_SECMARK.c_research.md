# Research: sources/linux/net/netfilter/xt_SECMARK.c

## Purpose
`xt_SECMARK.c` implements the `SECMARK` target, assigning Linux security subsystem secmarks to packets.

## Important APIs/Data Structures
It supports revision 0 `struct xt_secmark_target_info` and revision 1 `struct xt_secmark_target_info_v1`. The module maintains a global `mode`, currently supporting `SECMARK_MODE_SEL`. LSM integration uses `security_secctx_to_secid()`, `security_secmark_relabel_packet()`, and secmark refcount helpers.

## Control Flow
Checkentry restricts rules to mangle or security tables, prevents mixing modes, validates the mode, maps the security context string to a secid, verifies relabel permission, increments the LSM secmark refcount, and stores the hidden secid. Runtime writes that secid to `skb->secmark` and continues. Destroy decrements the LSM secmark refcount.

## Dependencies
The file depends on x_tables, skb secmark support, and Linux security module secmark APIs.

## Integration Points
It registers `SECMARK` revisions 0 and 1 for IPv4 and optional IPv6. It commonly feeds `CONNSECMARK` rules that save packet marks into conntrack entries.

## Risks
The global mode means mixed future modes cannot coexist. Security context strings must be nul-terminated before LSM lookup. Refcount decrement depends on successful checkentry pairing.

## Test/Build Signals
Build with an LSM supporting secmarks. Test valid/invalid contexts, relabel permission failures, table restrictions, revision 0/1 usersize hiding, IPv6 registration, and pairing with CONNSECMARK.
