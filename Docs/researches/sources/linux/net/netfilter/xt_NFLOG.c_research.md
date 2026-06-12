# Research: sources/linux/net/netfilter/xt_NFLOG.c

## Purpose
`xt_NFLOG.c` implements the `NFLOG` target, sending packet log records to the nfnetlink logging subsystem.

## Important APIs/Data Structures
It consumes `struct xt_nflog_info` with group, copy length, threshold, flags, and prefix. Runtime populates `struct nf_loginfo` with `NF_LOG_TYPE_ULOG`.

## Control Flow
Runtime maps the copy-length flag to `NF_LOG_F_COPY_LEN`, calls `nf_log_packet()`, and continues. Checkentry validates allowed flags and prefix termination, then gets a ULOG logger reference, autoloading `nfnetlink_log` for non-nft-compat callers if necessary. Destroy releases the logger.

## Dependencies
The file depends on x_tables and nf_log with nfnetlink logging support.

## Integration Points
It registers `NFLOG` for IPv4 and optional IPv6 and declares a soft dependency on `nfnetlink_log`.

## Risks
Missing logger support blocks rule insertion. nft compatibility avoids module autoload. Prefix and flag validation are the main userspace input guards.

## Test/Build Signals
Build with nfnetlink_log. Test logger autoload, invalid flags, unterminated prefix, group/copy-length behavior, IPv6 variant, and destroy logger release.
