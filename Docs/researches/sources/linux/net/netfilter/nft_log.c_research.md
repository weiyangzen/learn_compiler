# Research: sources/linux/net/netfilter/nft_log.c

## Purpose
`nft_log.c` implements the nftables `log` expression, sending packet log records either through kernel logging, nfnetlink logging, or audit logging.

## Important APIs/data structures
The private state is `struct nft_log`, containing `struct nf_loginfo` and an optional prefix string. Key functions are `nft_log_eval()`, `nft_log_eval_audit()`, `nft_log_init()`, `nft_log_destroy()`, and `nft_log_dump()`.

## Control flow
Init defaults to `NF_LOG_TYPE_LOG`, rejects simultaneous level and group, switches to ULOG when group is present, copies an optional prefix, parses log level/flags or ULOG group/snaplen/qthreshold, and obtains the matching logger unless the level is audit. Evaluation emits audit records for audit level; otherwise it calls `nf_log_packet()` with family, hook, devices, loginfo, and prefix. Destroy frees prefix and releases logger references except for audit. Dump reconstructs the configured attributes.

## Dependencies
The file depends on nf_tables, nf_log, audit logging, IP/IPv6 packet logging helpers, netdevice data, and module request helpers for `nf_log_syslog` and `nfnetlink_log`.

## Integration points
It registers expression name `log`. Logger autoloading is triggered through `nft_request_module()` when no logger is present.

## Risks
Prefix ownership must distinguish allocated strings from the static empty prefix. Audit logging bypasses logger reference acquisition, so destroy must mirror that decision. LOG and ULOG attribute combinations are mutually exclusive and must remain validated. Missing logger modules can return `-EAGAIN` to retry rule creation.

## Test/build signals
Runtime tests should cover default warning logs, prefix logs, audit level, ULOG group with snaplen/qthreshold, invalid level/group combinations, logger module autoload, dump output, and module unload with no leaked logger refs.
