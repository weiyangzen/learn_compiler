# Research: sources/linux/net/netfilter/nf_conntrack_amanda.c

## Purpose
`nf_conntrack_amanda.c` implements a conntrack helper for the Amanda backup protocol. It scans UDP control replies from Amanda servers, extracts dynamically advertised TCP ports, and installs expectations for related data, message, index, or state connections.

## Important APIs/Data Structures
The helper uses `struct nf_conntrack_helper amanda_helper[2]` for IPv4 and IPv6 UDP port 10080. `search[]` stores textsearch configurations for protocol tokens such as `CONNECT`, newline, `DATA`, `MESG`, `INDEX`, and `STATE`. `amanda_exp_policy` limits expected connections to four with a 180-second timeout. `nf_nat_amanda_hook` is an RCU-published NAT integration hook exported for the NAT helper.

## Control Flow
`amanda_help()` ignores original-direction packets and refreshes the master UDP timeout for server replies. It searches the payload for a `CONNECT` block, bounds it by newline, then scans for each supported port-bearing keyword. For each valid port, it allocates an expectation, initializes it from the master tuple toward the client/server addresses, and either delegates packet mangling and expectation registration to NAT or calls `nf_ct_expect_related()` directly.

Module initialization compiles all textsearch patterns with the selected algorithm, then registers the two helpers. Cleanup unregisters helpers and destroys textsearch configurations.

## Dependencies
The helper depends on UDP skb parsing, Linux textsearch, conntrack helper and expectation APIs, event cache logging, RCU for the NAT hook, and module parameter handling. NAT integration is optional and external.

## Integration Points
The conntrack helper framework invokes `amanda_help()` for matching Amanda control flows. Expectations created here are consumed by conntrack core when the related TCP connection appears. NAT helpers can intercept through `nf_nat_amanda_hook` to rewrite payload ports and register adjusted expectations.

## Risks
The parser is payload-sensitive: malformed or truncated control packets can stop scanning or produce drops when expectations cannot be allocated or installed. Port parsing uses decimal text and rejects zero or overlong values. The helper extends the master UDP timeout, so misclassification could keep entries alive longer. NAT hook use requires RCU dereference and correct expectation ownership.

## Test/Build Signals
Build coverage requires conntrack helper and textsearch support. Runtime signals include successful helper registration for IPv4 and IPv6, correct expectation creation for each Amanda keyword, NAT and non-NAT behavior, failure handling for allocation/expectation insertion, and cleanup that unregisters helpers and frees all textsearch configurations.
