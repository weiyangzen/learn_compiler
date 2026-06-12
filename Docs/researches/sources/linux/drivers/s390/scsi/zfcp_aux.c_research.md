# Research: sources/linux/drivers/s390/scsi/zfcp_aux.c

## Purpose
This file provides zfcp module initialization and auxiliary object lifecycle management. It creates driver caches, registers the Fibre Channel transport and CCW driver, processes an optional initial device parameter, allocates adapter resources, manages status-read refill work, and creates/removes adapter and remote-port objects.

## Important APIs/Data Structures
- Module parameter `device` accepts an initial `busid,wwpn,lun` tuple.
- `zfcp_module_init()` and `zfcp_module_exit()` register and unregister global zfcp infrastructure.
- `zfcp_get_port_by_wwpn()` looks up and references a port on an adapter.
- `zfcp_status_read_refill()` maintains long-running status-read requests.
- `zfcp_adapter_enqueue()`, `zfcp_adapter_unregister()`, and `zfcp_adapter_release()` manage adapter lifetime.
- `zfcp_port_enqueue()` creates a remote port device and adds it to the adapter port list.

## Control Flow
Module init warns if experimental DIX is enabled, creates hardware-aligned FSF QTCB and FC request caches, attaches the FC transport, registers the CCW driver, and optionally configures the initial device. Initial device setup parses bus ID, WWPN, and LUN, sets the CCW device online, finds the adapter and port, flushes remote-port work, and adds the LUN. Module exit unregisters the CCW driver, releases the FC transport, and destroys caches.

Adapter enqueue takes a CCW device reference, allocates and initializes `struct zfcp_adapter`, sets up diagnostics, QDIO, low-memory mempools, request lists, debug features, workqueue, FC generic services, locks, waitqueues, ERP thread, service-level reporting, driver data, sysfs groups, and DMA parameters. Failure paths cancel work and tear down initialized subsystems before dropping the final adapter reference. Adapter unregister mirrors the setup path and removes sysfs, SCSI, FC, ERP, debug, and QDIO resources. Port enqueue references the adapter, prevents duplicate WWPNs, initializes port device state and work items, registers the device, links it into the adapter list, and marks it running.

## Dependencies
The file depends on Linux module, slab, seq_file, mempool, workqueue, device, and FC transport APIs. It depends on zfcp headers for external subsystem functions: CCW, FSF, FC, QDIO, ERP, SCSI, sysfs, debug, diagnostics, request lists, and unit creation.

## Integration Points
Global initialization integrates zfcp with the common I/O CCW layer and the SCSI FC transport. Adapter enqueue is called from CCW online handling and supplies resources used by FSF, QDIO, ERP, debug, SCSI, FC scanning, and sysfs. Port enqueue creates child devices that later participate in SCSI remote-port and unit management.

## Risks
The adapter setup path has many partial-initialization stages; missing cleanup can leak mempools, workqueues, debug registrations, or device references. Status-read refill must trigger recovery if all status buffers are lost. Initial device parsing must reject malformed tuples without dereferencing missing devices. Port and adapter lists rely on reference counting and locks to avoid use-after-free during CCW removal or asynchronous work.

## Test/Build Signals
Build signals include successful linking with the zfcp composite object and all external zfcp subsystem symbols. Runtime checks include module load/unload, `device=` parameter parsing, CCW online creating one adapter, sysfs group creation, status-read refill behavior, port creation by WWPN, duplicate-port rejection, and fault-injection of allocation/setup failures to verify cleanup paths.
