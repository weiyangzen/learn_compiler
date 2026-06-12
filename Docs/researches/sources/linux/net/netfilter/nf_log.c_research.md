# Research: sources/linux/net/netfilter/nf_log.c

## Purpose
`nf_log.c` implements the Netfilter logging registry and per-network-namespace logger selection interface. It lets logger modules register by protocol family and log type, lets namespaces bind a default logger, dispatches packet and trace log events, provides bounded log buffers, and exposes proc/sysctl controls.

## Important APIs/data structures
- Global `loggers[NFPROTO_NUMPROTO][NF_LOG_TYPE_MAX]` stores registered logger implementations under RCU.
- Per-net `net->nf.nf_loggers[pf]` stores selected default loggers.
- `nf_log_register()`, `nf_log_unregister()`, `nf_log_set()`, `nf_log_unset()`, `nf_log_bind_pf()`, and `nf_log_unbind_pf()` manage registration and binding.
- `nf_logger_find_get()` and `nf_logger_put()` manage logger module references.
- `nf_log_packet()` and `nf_log_trace()` dispatch log calls.
- `nf_log_buf_open()`, `nf_log_buf_add()`, and `nf_log_buf_close()` provide a fixed-size printk buffer.

## Control flow
Logger registration is serialized by `nf_log_mutex` and published through RCU. Packet logging obtains either the explicitly requested logger type or the namespace default logger under RCU, formats the prefix, and invokes the logger's `logfn`. Procfs iteration prints each protocol family's selected logger and available logger names. Sysctl writes parse logger names, bind `NONE` as unbound, and otherwise select a registered logger.

Buffer allocation prefers `kmalloc` but falls back to a single emergency buffer with bottom halves disabled. Closing the buffer prints one complete line and frees or returns the emergency buffer.

## Dependencies
The file depends on procfs, sysctl, seq_file, RCU, module refcounting, printk, and `nf_internals.h`. It does not format packet protocol details itself; concrete logger modules supply `logfn` implementations.

## Integration points
`nf_log_syslog.c` registers the syslog logger implementations consumed here. Netfilter rules and tracing call `nf_log_packet()` or `nf_log_trace()`. Network namespace setup calls `netfilter_log_init()` to register per-net proc/sysctl state.

## Risks
Logger binding and registration combine mutex-protected updates with RCU reads; missing synchronization could expose freed logger pointers. The emergency buffer is single-use and protected by disabling bottom halves; misuse could deadlock softirq contexts. Sysctl string matching uses registered logger names and must reject unknown values cleanly. `NFPROTO_INET` reference handling must get and put both IPv4 and IPv6 loggers symmetrically.

## Test/build signals
Build coverage should include procfs and sysctl on/off combinations. Runtime signals include `/proc/net/netfilter/nf_log`, `/proc/sys/net/netfilter/nf_log/*`, correct logger autoload/reference behavior, logging with explicit and default loggers, and no buffer overflow warning from `nf_log_buf_add()`.
