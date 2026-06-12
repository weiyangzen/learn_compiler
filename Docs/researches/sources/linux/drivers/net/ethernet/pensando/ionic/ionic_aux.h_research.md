# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_aux.h

## Purpose
`ionic_aux.h` declares the auxiliary-bus registration interface used by the Ionic Ethernet driver.

## Important APIs/Data Structures
The header exposes `ionic_auxbus_register(struct ionic_lif *lif)` and `ionic_auxbus_unregister(struct ionic_lif *lif)`. It intentionally keeps the API narrow and does not expose `struct ionic_aux_dev` internals; those are defined in `ionic_api.h` and implemented in `ionic_aux.c`.

## Control Flow
Callers register after a LIF has been initialized and registered, allowing `ionic_aux.c` to inspect firmware capabilities and add an RDMA auxiliary device if supported. Callers unregister before LIF teardown or reset cleanup so auxiliary clients are removed before underlying queue/admin resources disappear.

## Dependencies
The functions require a valid `struct ionic_lif`, defined by the LIF implementation headers. The implementation depends on auxiliary bus support and Ionic capability bits.

## Integration Points
`ionic_bus_pci.c` uses this header for probe, remove, and reset sequencing. RDMA-facing API details are provided through `ionic_api.h`, while this header is only for Ethernet core lifecycle calls.

## Risks
Because unregister must precede LIF resource destruction, incorrect call order can leave auxiliary clients with stale pointers. The header does not encode capability or state requirements, so callers must follow the lifecycle established in PCI probe/remove/reset paths.

## Test/Build Signals
Build signals are successful inclusion by the PCI bus file and linkage against `ionic_aux.o`. Runtime signals include no auxiliary device for non-RDMA LIFs, one device for RDMA-capable LIFs, and clean unregister during driver removal and PCI reset.
