# Research: sources/linux/tools/testing/selftests/net/netfilter/nf_queue.c

## Purpose
`nf_queue.c` is a user-space nfnetlink queue consumer used by several netfilter queue tests. It binds a queue, receives packet metadata/payload, optionally delays or reorders verdicts, and sends accept or queue-forward verdicts.

## Important APIs/Data Structures
The central `options` struct controls packet counting, GSO flag, fail-open, out-of-order mode, bogus verdict mode, queue numbers, timeout, verdict, and delay. It uses libmnl, `NETLINK_NETFILTER`, `NFNL_SUBSYS_QUEUE`, `NFQNL_MSG_CONFIG`, `NFQNL_MSG_VERDICT`, `NFQA_*` attributes, and per-hook `queue_stats[5]`.

## Control Flow
`main()` sets defaults, parses CLI options, and enters `mainloop()`. `open_queue()` opens/binds netlink, binds the queue, sets copy mode and flags, and applies receive timeout. The main loop receives netlink messages, parses packet headers in `queue_cb()`, optionally sleeps, emits bogus verdicts, buffers verdicts for out-of-order release, or sends the configured verdict immediately.

## Dependencies
It requires libmnl and Linux nfnetlink queue headers. Runtime use requires nftables/iptables rules that queue packets to the selected queue number.

## Integration Points
`br_netfilter_queue.sh` starts `./nf_queue -t 5`; other netfilter queue tests in the Makefile can use options like `-Q`, `-O`, `-b`, `-o`, and `-G` to exercise kernel queue behavior.

## Risks
The code exits on most netlink errors, except selected bogus-verdict `ENOENT` and transient `ENOBUFS`/`EINTR`. Out-of-order mode batches 16 IDs and sends verdicts in reverse, so tests must generate enough queued packets.

## Test/Build Signals
With `-c`, it prints per-hook packet counts and total. Otherwise success is usually a clean timeout exit after `SO_RCVTIMEO`; command failures print perror diagnostics.
