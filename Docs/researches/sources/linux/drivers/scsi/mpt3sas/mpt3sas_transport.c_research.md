# Research: sources/linux/drivers/scsi/mpt3sas/mpt3sas_transport.c

## Purpose
Implements the MPT3SAS driver glue to the Linux SAS transport class. It creates and removes SAS ports, phys, and remote phys for HBA and expander topology, exposes link/error operations through `sas_function_template`, and handles SMP passthrough jobs issued through bsg.

## Important APIs/Data Structures
Key exported driver APIs include `mpt3sas_transport_done`, `mpt3sas_transport_port_add`, `mpt3sas_transport_port_remove`, `mpt3sas_transport_add_host_phy`, `mpt3sas_transport_add_expander_phy`, and `mpt3sas_transport_update_links`. Internal helpers operate on `struct _sas_node`, `struct _sas_port`, `struct _sas_phy`, `struct hba_port`, `struct sas_phy`, and `struct sas_rphy`. SMP wire structures include report-manufacture, phy-error-log, and phy-control request/reply layouts. `mpt3sas_transport_functions` wires `.get_linkerrors`, `.phy_reset`, `.phy_enable`, `.set_phy_speed`, and `.smp_handler` into the SAS transport layer.

## Control Flow
Topology updates start by finding a parent `_sas_node` from an HBA or expander SAS address, reading firmware SAS device pages for `sas_identify`, allocating a `sas_port`, attaching all matching phys, allocating the correct end-device or expander `sas_rphy`, then registering it with `sas_rphy_add`. Removal reverses the list membership and transport objects, with special handling for HBA multipath and virtual phys. Transport operations translate SAS class requests into either config-page accesses for local HBA phys or SMP passthrough commands for expander phys. SMP commands serialize through `ioc->transport_cmds.mutex`, allocate/map DMA buffers, submit an MPT request with `ioc->put_smid_default`, wait for completion through `mpt3sas_transport_done`, and trigger a hard reset on timeout.

## Dependencies
Depends on Linux SCSI/SAS transport headers, bsg buffers, DMA mapping, completions, spinlocks, and MPT3SAS base/config APIs from `mpt3sas_base.h`. It calls firmware config helpers such as `mpt3sas_config_get_sas_device_pg0`, `mpt3sas_config_get_phy_pg0`, and `mpt3sas_config_set_sas_iounit_pg1`, and relies on controller callbacks such as `build_sg`, `put_smid_default`, and `mpt3sas_base_sas_iounit_control`.

## Integration Points
The global `mpt3sas_transport_template` is the transport template used by the wider mpt3sas host driver. The callbacks are invoked from SAS sysfs and bsg paths, while topology helpers are used by discovery/event code that tracks devices, expanders, HBA ports, and link changes.

## Risks
The code is sensitive to concurrent discovery, host reset, and PCI error recovery; most command paths reject work during recovery but topology state can still be stale. SMP passthrough uses timeouts and shared command state, so missing completions can force controller resets. Port/phy list handling depends on correct locking and matching `hba_port` pointers, especially when multipath and virtual phys are enabled. Link-rate and phy-control code must preserve firmware page state for unrelated phys.

## Test/Build Signals
Build requires `mpt3sas_base.h`, SCSI transport SAS, bsg, and MPT MPI config definitions. Useful runtime signals are SAS topology appearing under sysfs, `smp_utils` access through expander bsg nodes, link error counters updating, successful phy reset/enable/speed sysfs operations, and no leaked ports/phys across device removal or host reset.
