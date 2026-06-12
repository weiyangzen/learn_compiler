# Research: sources/linux/security/apparmor/include/net.h

## Purpose
This header defines AppArmor network mediation permissions, socket security context layout, audit helpers, secmark support, and public network permission APIs.

## Important APIs/data structures
Network permissions map read/write/create/delete/open-style bits to send, receive, shutdown, connect, accept, bind, listen, setopt, and getopt. `struct aa_sk_ctx` stores the socket label and peer labels under RCU. `DEFINE_AUDIT_NET()` and `DEFINE_AUDIT_SK()` initialize network audit records. `struct aa_secmark` maps secmark labels to audit/deny behavior and secids.

## Control flow
Network hooks check address-family permissions with `aa_af_perm()` or socket-instance permissions with `aa_sk_perm()`. Lower-level helpers match policy state to protocol/type, compute permissions, and audit through `audit_net_cb()`. Secmark checks compare packet secmarks to label policy.

## Dependencies
It depends on Linux socket/path types and AppArmor apparmorfs, label, permission, and policy headers. The socket blob offset comes from `apparmor_blob_sizes`.

## Integration points
`lsm.c` allocates and frees `aa_sk_ctx`, labels sockets, handles Unix peer setup, and calls `aa_sk_perm()` and `apparmor_secmark_check()`. `policy.h` embeds `aa_secmark` arrays in rulesets. Apparmorfs feature entries expose network support through `aa_sfs_entry_network` and `aa_sfs_entry_networkv9`.

## Risks
Socket labels and peer labels are RCU-managed and must be referenced carefully. Unix sockets have path and peer-label rules that differ from generic AF checks. Secmark handling can drop packets when labels are unavailable. Permission bit reuse means network masks must be interpreted in the correct class.

## Test/build signals
Build signals include socket hook compilation with and without `CONFIG_NETWORK_SECMARK`. Runtime signals include allowed/denied socket create, bind, listen, connect, accept, send/receive, getsockopt/setsockopt, peer security retrieval, and secmark packet filtering.
