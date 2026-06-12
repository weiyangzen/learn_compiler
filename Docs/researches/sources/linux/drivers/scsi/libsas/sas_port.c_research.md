# Research: sources/linux/drivers/scsi/libsas/sas_port.c

## Purpose
Implements libsas port formation, wide-port membership, port deformation, port event handling, and per-host port initialization.

## Important APIs/Data Structures
Important functions include `sas_deform_port`, `sas_porte_bytes_dmaed`, `sas_porte_broadcast_rcvd`, `sas_porte_link_reset_err`, `sas_porte_timer_event`, `sas_porte_hard_reset`, `sas_register_ports`, and `sas_unregister_ports`. Internal helpers include `phy_is_wideport_member`, `sas_resume_port`, `sas_form_port_add_phy`, `sas_form_port`, and `sas_init_port`. Key state lives in `struct asd_sas_port`: phy list, device lists, discovery lists, `sas_addr`, `attached_sas_addr`, protocol fields, `phy_mask`, `num_phys`, `port_dev`, `suspended`, and transport `struct sas_port`.

## Control Flow
When bytes are DMAed on a phy, `sas_form_port` either validates the existing port, resumes a suspended port, joins a matching wide port, or claims an empty port. It creates a transport `sas_port` when needed, adds the phy, notifies the low-level driver, starts domain discovery, and forces revalidation for existing expander ports. Deformation unregisters devices and destroys domain devices when the last phy leaves, or removes only the phy from a still-wide port, updates target identity, calls the low-level deformed callback, clears port fields when empty, and may schedule expander revalidation. Broadcast events schedule domain revalidation and flush discovery work; reset/timer errors deform the port.

## Dependencies
Depends on libsas internal helpers, SCSI SAS transport port APIs, discovery APIs, domain-device lifetime helpers, LLDD port callbacks, spinlocks, and the host adapter `phy_port_lock`.

## Integration Points
Phy events from `sas_phy.c` and port events dispatched through `sas_port_event_fns` drive this file. `sas_init.c` initializes and unregisters ports through `sas_register_ports` and `sas_unregister_ports`. Discovery integration uses `sas_discover_event`, `sas_init_disc`, `sas_unregister_domain_devices`, and `sas_destruct_devices`. SCSI transport integration uses `sas_port_alloc`, `sas_port_add`, `sas_port_add_phy`, `sas_port_delete_phy`, and `sas_port_delete`.

## Risks
Wide-port matching is based on attached SAS address and optionally local SAS address under `strict_wide_ports`; mistakes can incorrectly merge or split paths. Port deformation updates both transport objects and libsas topology lists, so ordering matters for stale device references. Several paths flush the discovery queue synchronously, which can affect latency and deadlock risk if called from the wrong context. The code uses `BUG_ON` if `sas_port_alloc` fails after port selection.

## Test/Build Signals
Build signals include successful linkage with discovery, device lifetime, and SCSI SAS transport APIs. Runtime signals include correct wide-port formation, `pathways` updates on expander devices, discovery events after new port formation, revalidation after broadcast and expander membership changes, clean teardown of last-phy ports, and low-level `lldd_port_formed`/`lldd_port_deformed` callback invocation.
