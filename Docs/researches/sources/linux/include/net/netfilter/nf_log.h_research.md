# Research: sources/linux/include/net/netfilter/nf_log.h

## Purpose
Defines the kernel-side netfilter logging backend contract, log metadata, logger registration, per-family binding, packet trace logging, and buffered log construction helpers.

## Important APIs/Data Structures
`enum nf_log_type` distinguishes LOG and ULOG backends. `struct nf_loginfo` carries LOG level/flags or ULOG group, threshold, copy length, and flags. `nf_logfn` is the backend callback signature, and `struct nf_logger` names a backend with type, callback, and module owner. Public APIs register/unregister loggers, bind/unbind loggers per net namespace and protocol family, acquire/release logger modules, emit `nf_log_packet()` or `nf_log_trace()`, and build text through `nf_log_buf_*()`.

## Control Flow
Backends register a `nf_logger`; namespace policy binds one logger per protocol family; packet or trace sites call `nf_log_packet()`/`nf_log_trace()`, which dispatch through the selected backend callback with packet, hook, devices, log info, and formatted prefix.

## Dependencies
Depends on core netfilter identifiers, UAPI log types, sk_buffs, net devices, modules, network namespaces, and printf format checking.

## Integration Points
Per-net logger pointers live in `struct netns_nf`. nftables, iptables targets, and tracing paths can use the same dispatch API. Module aliases allow family/type autoloading.

## Risks
Logger binding is namespace-sensitive and gated by `sysctl_nf_log_all_netns`; wrong binding can expose logs across namespaces or fail to log. ULOG copy length is only meaningful when `NF_LOG_F_COPY_LEN` is set. Backend module references must be balanced through find/get and put paths.

## Test/Build Signals
Build signals include logger modules resolving `MODULE_ALIAS_NF_LOGGER`. Runtime signals include successful registration, namespace binding, packet log output with expected prefix and hook metadata, trace log output, and balanced module refcounts when loggers are selected and released.
