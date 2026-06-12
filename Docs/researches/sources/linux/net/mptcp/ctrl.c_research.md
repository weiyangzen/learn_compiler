# Research: sources/linux/net/mptcp/ctrl.c

## Purpose

`ctrl.c` owns per-network-namespace MPTCP control settings, sysctl registration, active-MPTCP blackhole detection, and core MPTCP subsystem initialization.

## Important APIs/Data Structures

- `struct mptcp_pernet` stores sysctl-visible settings: enablement, checksum policy, path manager, scheduler, close/add-address timeouts, stale loss count, join-id0 policy, and blackhole state.
- Getter APIs such as `mptcp_is_enabled()`, `mptcp_get_add_addr_timeout()`, `mptcp_get_pm_type()`, `mptcp_get_path_manager()`, and `mptcp_get_scheduler()` expose per-net settings.
- `mptcp_sysctl_table` defines the `net/mptcp` sysctl entries.
- `mptcp_active_disable()`, `mptcp_active_should_disable()`, `mptcp_active_enable()`, and `mptcp_active_detect_blackhole()` implement active-side fallback after suspected MP_CAPABLE drops.
- `mptcp_init()` and `mptcpv6_init()` initialize the core and optional IPv6 support.

## Control Flow

Per-net initialization allocates `struct mptcp_pernet`, fills defaults, and registers a namespace-specific sysctl table. Sysctl writes for scheduler and path manager validate names through the registered scheduler/path-manager lists before committing. `pm_type` and `path_manager` writes keep the numeric and string forms synchronized. Available scheduler/path-manager sysctls allocate a temporary buffer and fill it from registered providers.

Blackhole handling records a timestamp and increments a disable counter when active MP_CAPABLE SYNs appear to be dropped. `mptcp_active_should_disable()` applies exponential backoff capped at 64 times the configured base timeout. A successful non-loopback active connection resets the counter. SYN retransmission tracking falls back early to TCP once the configured retransmission threshold or expiry condition is met.

`mptcp_init()` initializes join cookies and protocol state, then registers per-net operations. IPv6 init delegates to the protocol IPv6 initializer when configured.

## Dependencies

The file depends on net namespace generic storage, optional sysctl support, TCP timeout constants, scheduler and path-manager registries from MPTCP internals, MPTCP MIB counters, socket state helpers, and protocol initialization functions declared in `protocol.h`.

## Integration Points

Other MPTCP code reads these getters for checksum negotiation, ADD_ADDR retransmission timeout, close timeout, path-manager mode, scheduler selection, join-id0 policy, and stale subflow detection. User space configures behavior through `net/mptcp/*` sysctls. Blackhole detection integrates with subflow SYN retransmission and fallback paths, updating MIB counters.

## Risks

Sysctl table duplication for non-init namespaces must free the correct table on unregister. Path-manager and scheduler names are RCU-protected and can fail with `-ENOENT` if a provider is unavailable. Blackhole backoff uses memory barriers around timestamp/counter updates; weakening ordering could produce incorrect disable windows. Loopback success intentionally does not reset blackhole state.

## Test/Build Signals

Build with and without `CONFIG_SYSCTL`, with optional IPv6 MPTCP. Runtime signals include visible `net/mptcp` sysctls, valid rejection of unknown scheduler/path-manager names, synchronized `pm_type` and `path_manager`, MIB `Blackhole` increments on active fallback, and active MPTCP re-enable after successful non-loopback connections or timeout expiry.
