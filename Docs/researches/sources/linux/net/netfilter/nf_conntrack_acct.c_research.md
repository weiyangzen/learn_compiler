# Research: sources/linux/net/netfilter/nf_conntrack_acct.c

## Purpose
`nf_conntrack_acct.c` provides the global default for conntrack flow accounting. It initializes each net namespace's accounting sysctl from the module parameter.

## Important APIs/Data Structures
The file defines the `acct` module parameter as `nf_ct_acct`. The only function is `nf_conntrack_acct_pernet_init(struct net *net)`, which copies the default into `net->ct.sysctl_acct`.

## Control Flow
At module or subsystem setup time, the conntrack per-net initialization path calls `nf_conntrack_acct_pernet_init()`. The function performs a single assignment, so later accounting extension allocation decisions can consult the namespace-local sysctl.

## Dependencies
It depends on netfilter, module parameter support, conntrack core types, and conntrack extension/accounting headers. Actual counter storage and updates are implemented elsewhere through the accounting extension.

## Integration Points
The integration point is `nf_conntrack_init_net()` in conntrack core, which invokes this per-net initializer. Runtime accounting behavior is consumed by extension allocation and counter update helpers in the wider conntrack stack.

## Risks
The file itself has little logic, but its default influences memory and CPU overhead for every namespace. Changing the module parameter only sets defaults for per-net initialization; existing namespaces can diverge through their own sysctl values.

## Test/Build Signals
Build coverage requires conntrack accounting headers. Runtime signals are that new namespaces inherit the configured `acct` default, and conntrack entries allocate or skip accounting extensions according to the resulting namespace setting.
