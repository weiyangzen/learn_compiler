# Research: sources/linux/drivers/scsi/lpfc/lpfc_nl.h

## Purpose
Defines lpfc Fibre Channel transport event registration masks and driver-to-application event payload layouts. The header documents the netlink/fc transport event categories emitted by the lpfc driver for link, RSCN, ELS, fabric, SCSI, board, adapter, dump, and temperature notifications.

## Important APIs/Data Structures
Important constants include `FC_REG_*_EVENT`, `FC_REG_EVENT_MASK`, temperature codes `LPFC_CRIT_TEMP`, `LPFC_THRESHOLD_TEMP`, and `LPFC_NORMAL_TEMP`, ELS subcategories such as `LPFC_EVENT_PLOGI_RCV` and `LPFC_EVENT_LOGO_RCV`, fabric subcategories such as `LPFC_EVENT_FABRIC_BUSY`, SCSI subcategories such as `LPFC_EVENT_QFULL`, board event `LPFC_EVENT_PORTINTERR`, and adapter event `LPFC_EVENT_ARRIVAL`. Payload structures include `lpfc_rscn_event_header`, `lpfc_els_event_header`, `lpfc_lsrjt_event`, `lpfc_logo_event`, `lpfc_fabric_event_header`, `lpfc_fcprdchkerr_event`, `lpfc_scsi_event_header`, `lpfc_scsi_varqueuedepth_event`, `lpfc_scsi_check_condition_event`, `lpfc_board_event_header`, `lpfc_adapter_event_header`, and `temp_event`.

## Control Flow
This header has no executable control flow. Event-producing code selects one or more registration bits, fills the common header fields first, appends subcategory-specific fields, and sends the payload one-way from driver to application through the FC transport event mechanism.

## Dependencies
Depends on fixed-width integer types and lpfc/fc transport event conventions. Consumers must agree on structure packing, field order, WWPN/WWNN byte arrays, event type values, subcategory values, and payload-length interpretation for flexible RSCN data.

## Integration Points
Included by lpfc C files that emit or describe asynchronous events. User-space management utilities registering for `FC_REG_EVENT_MASK` rely on these numeric categories and payload formats to decode RSCN data, ELS events, fabric busy/check errors, SCSI queue-depth/check-condition events, board interrupts, adapter arrival, and temperature changes.

## Risks
This is an ABI-like contract: changing constants or structure field order can break user-space decoders. The duplicate temperature code definitions must remain consistent. Flexible RSCN payloads require correct `payload_length` bounds. No explicit packing attributes are present, so producer and consumer assumptions about natural alignment must match the kernel/userspace transport ABI in use.

## Test/Build Signals
Build coverage comes from lpfc files including this header. Event tests should register each event mask, trigger representative link/RSCN/ELS/fabric/SCSI/temperature events, verify payload sizes and subcategories, and confirm older user-space tools still decode the structures.
