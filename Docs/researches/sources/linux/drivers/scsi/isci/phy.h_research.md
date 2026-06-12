# Research: sources/linux/drivers/scsi/isci/phy.h

## Purpose

`phy.h` declares the ISCI PHY object, PHY property structures, PHY counter identifiers, PHY state machine states, and the PHY API used by host, port, and libsas control paths. It is the contract for SAS/SATA link training, frame capture, link-rate reporting, power-consumption handoff, and libsas PHY management.

## Important APIs and Data Structures

`struct isci_phy` embeds the SCI state machine, owning port pointer, negotiated speed, attached protocol, PHY index, broadcast-change deferral flag, link-training flag, SATA timer, transport/link-layer register pointers, libsas `asd_sas_phy`, local SAS address, and the last received identify frame or signature FIS.

`struct sci_phy_cap` models transmitted SAS PHY capabilities with bitfields and parity. `struct sci_phy_proto` models initiator/target protocol bits from the transmit identification register. `struct sci_phy_properties`, `struct sci_sas_phy_properties`, and `struct sci_sata_phy_properties` describe common, SAS-specific, and SATA-specific PHY state.

`enum sci_phy_counter_id` names hardware counters for frames, DWORDs, sync loss, disparity, CRC, timeout, credit, short-frame, and speed-negotiation errors. `enum sci_phy_states` defines the base and starting substates from initial/stopped through SAS/SATA detection, speed negotiation, identify/signature-FIS wait, ready, resetting, and final.

The public API includes construction, initialization, start, stop, reset, resume, transport setup, event handling, frame handling, power consumption, SAS address getters, protocol getter, linkrate getter, libsas initialization, and `isci_phy_control`.

## Control Flow

The PHY state machine starts at `SCI_PHY_INITIAL`, initializes hardware into `SCI_PHY_STOPPED`, then enters `SCI_PHY_STARTING` and a set of substates. SAS paths wait for OSSP detection, SAS speed, identify address frame, optional power grant, and final ready. SATA paths wait for spin-up hold/power grant, SATA PHY detect, SATA speed, signature FIS, and final ready.

Events and unsolicited frames drive transitions. Host power-control grants call `sci_phy_consume_power_handler`. Link training completion transitions to `SCI_PHY_READY`, which notifies the controller/port. Resetting sends a hard reset for SAS SSP links or restarts OOB for non-SSP links.

## Dependencies

The header depends on Linux SCSI SAS and libsas headers, common ISCI definitions, and `sas.h` for SAS address and protocol-related declarations. It uses register structure types from included ISCI headers through API parameters.

Hardware dependencies include SATA signature-FIS and link-training timeout values, SCU transport and link-layer register blocks, SAS identify frames, SATA device-to-host FIS layout, and SAS link-rate/protocol definitions.

## Integration Points

Host code owns arrays of `struct isci_phy`, calls construction and initialization, starts/stops PHYs, and receives link-up/down events indirectly through PHY state transitions. Port code assigns PHYs to real or dummy ports and receives broadcast-change notifications. Libsas sees each `asd_sas_phy` initialized by `isci_phy_init` and calls `isci_phy_control` for management operations.

Unsolicited-frame control integrates through `sci_phy_frame_handler`, which consumes identify frames and signature FISes captured by host completion routing.

## Risks

The state list is shared between debug string generation and the enum definition through macros. Any edit to `PHY_STATES` changes both enum values and string indexes, so table users must remain synchronized.

`struct isci_phy` stores either SAS identify or SATA FIS data in a union exposed to libsas through `sas_phy.frame_rcvd`. Consumers must interpret it according to `protocol` and current state. Broadcast-change events can arrive before port assignment, so the deferral flag must be preserved until `sci_phy_set_port`.

The timeout constants influence hotplug detection and slow SATA devices. Too-short values can restart link training prematurely, while too-long values delay scan and recovery.

## Test and Build Signals

Build signals include matching prototypes for `phy.c`, valid `container_of` use in `to_iphy`, and available SAS/FIS/register types. State enum users must compile with the generated `PHY_STATES` values.

Runtime signals include correct libsas PHY registration, visible SAS addresses, link-rate reporting, successful PHY start/stop/reset control, proper event counter reads, stable SATA signature-FIS timeout behavior, and correct handling of broadcast-change events before and after port assignment.
