# Research: sources/linux/drivers/net/ethernet/sfc/ef100_netdev.h

## Purpose
`ef100_netdev.h` declares EF100 netdevice lifecycle and transmit helpers shared between the PCI/NIC layer and representor code.

## Important APIs and Data Structures
- `__ef100_hard_start_xmit()` is the common transmit entry point used by the main EF100 netdevice and representor netdevices.
- `ef100_netdev_event()` is the netdevice notifier callback registered by EF100 netdev setup.
- `ef100_probe_netdev()` and `ef100_remove_netdev()` are the lifecycle APIs called by PCI probe/remove.
- The header includes `ef100_rep.h` so the transmit helper can accept `struct efx_rep *`.

## Control Flow
The header has no executable flow. It exposes the flow implemented in `ef100_netdev.c`: PCI probe calls netdev probe, PCI remove calls netdev remove, netdevice notifiers call `ef100_netdev_event()`, and representor TX calls `__ef100_hard_start_xmit()` with a representor context.

## Dependencies
It depends on Linux `struct net_device`, `struct sk_buff`, notifier types, and EF100 representor declarations from `ef100_rep.h`. That include relationship means users of this header also see representor private type declarations.

## Integration Points
`ef100.c` includes this header for probe/remove. `ef100_rep.c` includes it to route representor TX through the parent EF100 datapath. `ef100_netdev.c` defines all declarations.

## Risks
- Including `ef100_rep.h` here couples the main netdev interface to representor definitions; circular include changes must be handled carefully.
- The shared transmit API relies on callers passing the correct `net_dev` for statistics and locking behavior; representors pass their own netdev plus parent `efx`.

## Test and Build Signals
The build should confirm that `ef100.c`, `ef100_netdev.c`, and `ef100_rep.c` agree on the transmit-helper signature and lifecycle function prototypes. Runtime signals come from the implementation files.
