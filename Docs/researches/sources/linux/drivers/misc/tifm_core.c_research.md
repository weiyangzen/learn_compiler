# Research: sources/linux/drivers/misc/tifm_core.c

## Purpose
`tifm_core.c` implements the TI FlashMedia core bus and adapter class. It provides the shared device model, workqueue, adapter allocation/registration, child socket device allocation, DMA helpers, and driver registration APIs used by TIFM host and card drivers.

## Important APIs/Data Structures
The file defines the `tifm` bus type, `tifm_adapter` class, global adapter IDR, and freezable workqueue. Exported APIs include `tifm_alloc_adapter()`, `tifm_add_adapter()`, `tifm_remove_adapter()`, `tifm_free_adapter()`, `tifm_alloc_device()`, `tifm_eject()`, `tifm_has_ms_pif()`, `tifm_map_sg()`, `tifm_unmap_sg()`, `tifm_queue_work()`, `tifm_register_driver()`, and `tifm_unregister_driver()`.

## Control Flow
Subsystem init creates the workqueue, registers the TIFM bus, then registers the adapter class. Host drivers allocate adapters, add them to the class with an ID, and allocate/register child `tifm_dev` devices when media appears. Bus matching compares socket media type against each `tifm_driver` id table. Probe calls the card driver's probe while holding an extra device reference; remove disables socket event callbacks, calls driver remove, clears the driver pointer, and drops the reference.

## Dependencies
The core depends on the Linux driver model, IDR, freezable workqueues, DMA mapping through the PCI parent, scatterlists, and definitions in `<linux/tifm.h>`.

## Integration Points
`tifm_7xx1.c` registers adapters and child socket devices through this core. Media/card protocol drivers register `struct tifm_driver` instances against the `tifm` bus. Sysfs exposes a per-device `type` attribute and uevents include `TIFM_CARD_TYPE`.

## Risks
The bus probe/remove lifetime model manually balances `get_device()` in probe with `put_device()` in remove, so probe failures and manual `sock->dev.driver = NULL` changes are sensitive. `type_show()` uses `sprintf()` without a newline, which is older sysfs style. DMA helpers assume the socket parent is a PCI device. Workqueue flush in adapter removal must drain host media-switch work before unregistering sockets.

## Test/Build Signals
Build requires module, driver core, IDR, and DMA support. Runtime validation should show `tifm` bus and `tifm_adapter` class registration, adapter ids assigned and removed, uevents with card type, child driver probe/remove callbacks, queued media work execution, and correct DMA map/unmap behavior for card drivers.
