# Research: sources/linux/drivers/net/netdevsim/psp.c

## Purpose
This file simulates PSP device support for netdevsim. It registers a PSP device, allocates receive SPIs, attaches driver-private association data, fakes encapsulation/decapsulation between peer netdevsim devices, updates PSP stats, and supports debugfs re-registration.

## Important APIs/Data Structures
Public entry points are `nsim_psp_init`, `nsim_psp_uninit`, `nsim_do_psp`, and `nsim_psp_handle_ext`. `nsim_psp_ops` implements PSP callbacks for config, SPI allocation, association add/delete, key rotation, and stats. `nsim_psp_caps` advertises supported PSP versions and association private-space size. PSP runtime fields live in `netdevsim.psp`.

## Control Flow
Initialization creates a `psp_dev`, publishes it through an RCU pointer, initializes the re-registration mutex, and creates `psp_rereg`. TX simulation looks up the skb association under RCU, verifies it belongs to the transmitting simulator, encapsulates using PSP core helpers, then either simulates peer decapsulation when the peer PSP device supports the version or leaves the packet as UDP/PSP while repairing the UDP checksum. Successful peer decapsulation saves an skb extension reference and updates RX/TX PSP stats. Uninit removes debugfs, unregisters the PSP device after RCU synchronization, and warns if associations remain.

## Dependencies
The file depends on PSP core APIs, skbuff extensions, RCU, UDP checksum helpers, IPv4/IPv6 headers, u64 stats synchronization, debugfs, and netdevsim peer forwarding.

## Integration Points
`netdev.c` calls PSP init/uninit for PF devices and calls `nsim_do_psp` in the transmit path before forwarding to the peer RX queue. PSP association private data stores the owning `struct netdevsim *`, making PSP policy bound to the simulator instance. Debugfs re-registration tests unregister/register behavior while associations may exist.

## Risks
RCU pointer lifetime for `ns->psp.dev` and skb extension references must be maintained across simulated receive. Association private data is cleared on delete and is used to reject packets from the wrong simulator. The code intentionally encodes generation in key byte zero, so generation/key semantics are simulator-specific. Re-registration while traffic is active stresses synchronization.

## Test/Build Signals
Build coverage requires `CONFIG_INET_PSP`; otherwise stubs are used. Tests should create PSP associations, transmit between paired devices with and without peer PSP support, verify stats, trigger `psp_rereg`, check association counts on teardown, and cover IPv4 and IPv6 checksum repair paths.
