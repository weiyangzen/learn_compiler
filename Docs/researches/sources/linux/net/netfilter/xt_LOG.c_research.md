# Research: sources/linux/net/netfilter/xt_LOG.c

## Purpose
`xt_LOG.c` implements the classic `LOG` target for IPv4 and IPv6 packet logging through the netfilter logger API.

## Important APIs/Data Structures
It consumes `struct xt_log_info`, carrying log level, flags, and prefix. Runtime builds `struct nf_loginfo` with `NF_LOG_TYPE_LOG` and calls `nf_log_packet()`.

## Control Flow
Checkentry accepts only IPv4 and IPv6, validates log level below 8 and prefix termination, then gets a logger reference, autoloading `nf_log_syslog` for non-nft-compat callers when needed. Runtime logs packet metadata and continues. Destroy releases the logger reference.

## Dependencies
The file depends on x_tables, nf_log, IPv4/IPv6 protocol headers, and the syslog netfilter logger.

## Integration Points
It registers `LOG` targets for IPv4 and optional IPv6 and declares a soft dependency on `nf_log_syslog`.

## Risks
Logger acquisition differs for nft compatibility mode, where autoload is not attempted. Prefix termination validation protects logger formatting. Missing logger support prevents rule insertion.

## Test/Build Signals
Build with nf_log_syslog and IPv6 variants. Test invalid levels, unterminated prefixes, module autoload behavior, nft-compat behavior, log output, and logger ref release on rule removal.
