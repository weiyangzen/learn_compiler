# Research: sources/linux/drivers/net/netdevsim/macsec.c

## Purpose
This file simulates MACsec hardware offload callbacks for netdevsim. It tracks a small table of SecY objects and RX secure channels, validates that SA operations reference existing parent objects, and exposes `NETIF_F_HW_MACSEC` capability.

## Important APIs/Data Structures
The public API is `nsim_macsec_init` and `nsim_macsec_teardown`. `nsim_macsec_ops` implements all `struct macsec_ops` callbacks for SecY, RXSC, RXSA, and TXSA add/update/delete. `struct nsim_macsec`, `struct nsim_secy`, and `struct nsim_rxsc` are declared in `netdevsim.h` and provide fixed-size simulator tables.

## Control Flow
Initialization assigns `netdev->macsec_ops`, enables the MACsec feature bit, and clears simulator state. SecY add finds a free slot, records SCI, and bumps the count; update and delete find by SCI, with delete clearing the slot. RXSC add first resolves its parent SecY, then records the RXSC SCI in that SecY. RXSA and TXSA callbacks do not store SA data; they validate parent SecY/RXSC presence and log debug information. Teardown currently has no additional cleanup.

## Dependencies
The file depends on the MACsec core API, `struct macsec_context`, SCI helpers, netdev logging, and feature plumbing from `netdevsim.h`.

## Integration Points
`netdev.c` initializes MACsec support for PF netdevsim devices. Linux MACsec offload configuration calls these callbacks through `netdev->macsec_ops`. The state is private to each `struct netdevsim`.

## Risks
The simulator supports only three SecYs and one RXSC per SecY, so tests must expect `-ENOSPC` for larger configurations. SA callbacks do not track packet numbers or keys, so they validate control-plane sequencing rather than real hardware programming. The find helpers match SCI only and do not check the `used` flag first, relying on zeroed unused slots.

## Test/Build Signals
Build coverage requires `CONFIG_MACSEC`; otherwise stubs are used. Runtime tests should add/update/delete SecYs, exceed table limits, add RXSC before/after parent SecY, exercise RXSA/TXSA callbacks with missing parents, and confirm the netdev advertises `NETIF_F_HW_MACSEC`.
