# Research: sources/linux/net/netfilter/ipvs/ip_vs_pe.c

## Purpose

`ip_vs_pe.c` manages the IPVS persistence engine registry. Persistence engines provide protocol- or application-specific keys for persistent connection templates.

## Important APIs/Data Structures

- `ip_vs_pe` is the global RCU list of registered persistence engines.
- `ip_vs_pe_mutex` serializes registration and unregistration.
- `__ip_vs_pe_getbyname()` searches the list and takes a module reference.
- `ip_vs_pe_getbyname()` performs lookup and module autoload.
- `register_ip_vs_pe()` and `unregister_ip_vs_pe()` update the registry and IPVS use count.

## Control Flow

Lookup scans registered engines under `rcu_read_lock()`. For each candidate, it tries to acquire the module reference before comparing the name; non-matching candidates have their module reference released. If the public lookup misses, it requests module `ip_vs_pe_<name>` and retries.

Registration increments the IPVS use count, rejects duplicate engine names while holding `ip_vs_pe_mutex`, and inserts the engine with `list_add_rcu()`. Unregistration removes the engine with `list_del_rcu()` and decrements the IPVS use count.

## Dependencies

- Uses kernel module references, RCU lists, mutexes, and module auto-loading.
- Depends on `<net/ip_vs.h>` for `struct ip_vs_pe` and IPVS use counting.
- The caller is responsible for RCU grace-period waits during module cleanup, as seen in persistence engine modules such as SIP.

## Integration Points

- Persistence-aware services and sync decoding call engine lookup by name.
- `ip_vs_pe_sip.c` registers one concrete engine through this registry.
- Sync backup processing uses `__ip_vs_pe_getbyname()` when a sync message carries PE name and data.

## Risks

- A caller that obtains a PE must release the module reference through the corresponding PE put path outside this file.
- Registry mutation is safe under mutex, but readers depend on RCU and module reference ordering.
- Duplicate names fail registration and decrement the IPVS use count.

## Test/Build Signals

- Builds with IPVS persistence engine support.
- Runtime registration logs show `[name] pe registered` and unregistered.
- Tests should cover lookup hit, autoload miss/hit, duplicate name rejection, and unregister while readers may still be active.
