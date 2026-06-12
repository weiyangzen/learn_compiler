# Research: sources/linux/include/linux/netpoll.h

## Purpose
Declares netpoll support for low-level network console, dump, and debugger paths that need network I/O in constrained contexts.

## Important APIs/Data Structures
`inet_addr` stores IPv4 or IPv6 addresses. `netpoll` describes local/remote device/address/port/MAC state, skb pool, and refill work. `netpoll_info` stores device-side refcounting, lock, TX queue, delayed work, and RCU cleanup. APIs include setup/free/cleanup, UDP send, skb send, poll enable/disable, and NAPI poll locking helpers.

## Control Flow
A client initializes `netpoll`, sets up a device, sends UDP/skb traffic through netpoll paths, and cleans up when done. With `CONFIG_NETPOLL`, NAPI poll locking spins on `poll_owner` when the device has netpoll info; disabled builds provide no-op stubs.

## Dependencies
Depends on netdevice, interrupts, RCU, lists, refcounts, workqueues, skb queues, semaphores, and NAPI structures.

## Integration Points
Used by netconsole, crash/debug transports, and code that must transmit without relying on the normal networking process context.

## Risks
Netpoll often runs with interrupts disabled or during failure handling; locking and allocation assumptions must be minimal. Poll-owner spinning must not be used without the right config/device state.

## Test/Build Signals
Build with and without `CONFIG_NETPOLL`. Tests should cover netconsole-like setup, IPv4/IPv6 addressing, transmit while interrupts are disabled, cleanup after device removal, and disabled-stub compilation.
