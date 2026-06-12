# Research: sources/linux/net/netfilter/ipvs/ip_vs_ctl.c

## Purpose
`ip_vs_ctl.c` implements the IPVS control plane. It owns service and destination configuration, service-table resizing, destination trash handling, global and per-namespace sysctls, procfs status output, legacy sockopt ioctl compatibility, generic netlink commands, netdevice notifications, statistics allocation/reset/export, and per-network-namespace control initialization and cleanup.

## Important APIs and Data Structures
- Service lookup and table management revolve around `struct ip_vs_service`, namespace-local `ipvs->svc_table`, `ip_vs_svc_hash()`, `ip_vs_svc_unhash()`, `__ip_vs_service_find()`, `__ip_vs_svc_fwm_find()`, `ip_vs_service_find()`, and `svc_resize_work_handler()`.
- Destination management uses `struct ip_vs_dest`, `ip_vs_add_dest()`, `ip_vs_edit_dest()`, `ip_vs_del_dest()`, `ip_vs_find_real_service()`, `ip_vs_find_tunnel()`, `ip_vs_find_dest()`, `ip_vs_rs_hash()`, and the destination trash helpers.
- Service lifecycle is handled by `ip_vs_add_service()`, `ip_vs_edit_service()`, `ip_vs_del_service()`, `ip_vs_flush()`, and `ip_vs_service_nets_cleanup()`.
- Statistics helpers include `ip_vs_stats_init_alloc()`, `ip_vs_stats_alloc()`, `ip_vs_stats_release()`, `ip_vs_stats_free()`, `ip_vs_copy_stats()`, `ip_vs_export_stats_user()`, `ip_vs_zero_stats()`, `ip_vs_zero_service()`, and `ip_vs_zero_all()`.
- Sysctl support is described by `vs_vars` and handlers such as `proc_do_defense_mode()`, `proc_do_sync_threshold()`, `ipvs_proc_est_cpulist()`, `ipvs_proc_est_nice()`, `ipvs_proc_run_estimation()`, `ipvs_proc_conn_lfactor()`, and `ipvs_proc_svc_lfactor()`.
- User interfaces are `ip_vs_sockopts` for legacy `IP_VS_SO_*` set/get commands and `ip_vs_genl_family` plus `ip_vs_genl_ops` for generic netlink `IPVS_CMD_*` commands.
- Namespace setup and teardown are exposed through `ip_vs_control_net_init()`, `ip_vs_control_net_cleanup()`, `ip_vs_register_nl_ioctl()`, `ip_vs_unregister_nl_ioctl()`, `ip_vs_control_init()`, and `ip_vs_control_cleanup()`.

## Control Flow
Per-namespace initialization creates locks and semaphores, initializes the service table pointer, real-server hash table, destination trash list and timer, service counters, estimator reload work, total stats, procfs files, and sysctl state. Global initialization registers a netdevice notifier; module-level registration later installs sockopt and generic netlink handlers.

Adding a service starts by pinning the module, resolving the scheduler and optional persistence engine, validating IPv6 and netmask constraints, allocating the first service table or connection table if needed, and registering netfilter hooks for the address family when this is the first service. The new service is allocated, bound to its scheduler and persistence engine, given an estimator, added to counters, hashed into the service table, and may trigger resize work. The first service flips `ipvs->enable` and starts estimator processing.

Editing a service may replace the scheduler after an RCU grace period, update flags, timeout and netmask, and adjust outbound-connection counters when the persistence engine changes. Deleting or flushing services unhashe them, unregisters conntrack, stops estimators, unbinds schedulers and persistence engines, unlinks destinations, puts destinations into trash, updates counters, unregisters hooks when the last service for an address family disappears, and tears down service tables when no services remain.

Adding or editing destinations validates weights, thresholds, tunnel types and addresses, reuses matching trash entries when possible, allocates stats and estimators for new destinations, binds the destination to its service, updates forwarding flags, hashes NAT/tunnel real-service lookup entries, resets cached routes on updates, and notifies schedulers through `add_dest`, `upd_dest`, or `del_dest`.

User control follows two paths. Legacy sockopts copy compact IPv4-era structures, enforce `CAP_NET_ADMIN`, then execute service, destination, timeout, daemon, zero, flush, and get operations under the appropriate locks. Generic netlink parses nested attributes for services, destinations, daemons and timeout configuration, supports IPv4/IPv6 and tunnel metadata, and dumps services, destinations, daemons, config, and version information.

## Dependencies
The file depends on IPVS core, connection, scheduler, persistence-engine, estimator, sync-daemon, protocol timeout, conntrack registration, and hook registration APIs. It uses RCU, hlist bit-locks, timers, delayed work, rwsems, mutexes, spinlocks, per-cpu counters, procfs seq files, sysctl registration, netdevice notifiers, generic netlink, legacy netfilter sockopts, IPv4/IPv6 route helpers, IPv6 defragmentation, and UAPI structs from `linux/ip_vs.h`.

## Integration Points
`ip_vs_ctl.c` feeds the packet path in `ip_vs_core.c` by creating services, destinations, connection tables, and hook registrations. Scheduler modules integrate through `ip_vs_scheduler_get()`, bind/unbind callbacks, and destination change callbacks. Persistence modules integrate through `ip_vs_pe_getbyname()` and optional `conn_out`. The FTP helper is indirectly supported by FTP service counters and NAT conntrack registration for port 21 services. Estimator code is started/stopped for total, service, and destination stats. Sync daemons are controlled via sockopt and generic netlink daemon commands. Netdevice down events clear destination route caches.

## Risks
The service table resizer permits concurrent lookups, configuration changes, and RCU walks; mistakes in `svc_resize_sem`, `svc_replace_sem`, seqcount, or table-id handling can expose duplicates, missed services, or freed tables. Destination trash preserves objects referenced by existing connections, so refcount and timer handling must stay exact. Legacy sockopts expose only IPv4-compatible views and must not misrepresent mixed-family services. Generic netlink accepts many nested combinations and must validate address family, tunnel mode, multicast daemon configuration, scheduler names, and persistence-engine names. Sysctl writes can restart estimator threads or resize connection/service tables and therefore cross lock domains. Non-init user namespaces get read-only restrictions for selected sysctls.

## Test and Build Signals
Build coverage should include `CONFIG_SYSCTL`, `CONFIG_PROC_FS`, `CONFIG_IP_VS_IPV6`, `CONFIG_IP_VS_NFCT`, `CONFIG_IP_VS_DEBUG`, and TCP/UDP/SCTP protocol options. Runtime tests should cover adding, editing, deleting, flushing, and dumping services and destinations through both generic netlink and legacy sockopts; service-table growth and shrink; destination trash reuse and expiry; mixed IPv4/IPv6 destination rejection/acceptance rules; tunnel destination lookup for IPIP, GUE, and GRE; sysctl writes for estimator and load factors; procfs `ip_vs`, `ip_vs_stats`, `ip_vs_stats_percpu`, and `ip_vs_status`; sync daemon start/stop; and netdevice-down route-cache invalidation.
