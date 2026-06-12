# Research: sources/linux/net/netfilter/xt_TRACE.c

## Purpose
`xt_TRACE.c` implements the `TRACE` target, marking packets so netfilter tracing/logging can report traversal.

## Important APIs/Data Structures
The target has no userspace payload. It sets `skb->nf_trace = 1` and uses nf_log references for trace output support.

## Control Flow
Checkentry obtains an `NF_LOG_TYPE_LOG` logger reference for the family. Runtime sets the trace bit and returns `XT_CONTINUE`. Destroy releases the logger reference.

## Dependencies
The file depends on x_tables, skb trace metadata, and nf_log. It declares a soft dependency on `nf_log_syslog`.

## Integration Points
It registers `TRACE` for IPv4 and optional IPv6 in the raw table. Later netfilter trace/log paths consume `skb->nf_trace`.

## Risks
Rule insertion fails if a logger cannot be acquired. The target only marks packets; useful output depends on configured logging infrastructure.

## Test/Build Signals
Build with nf_log_syslog. Test raw-table insertion, logger ref handling, packet trace output, IPv6 variant, and rule removal.
