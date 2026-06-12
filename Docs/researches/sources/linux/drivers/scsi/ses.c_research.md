# Research: sources/linux/drivers/scsi/ses.c

## Purpose

This file implements the SCSI Enclosure Services (SES) driver. It binds enclosure devices, reads SES diagnostic pages, registers Linux enclosure components, exposes component controls through enclosure callbacks, and matches discovered slots to SCSI devices, especially SAS-attached devices.

## Important APIs/data structures

- `struct ses_device` stores cached diagnostic page buffers for configuration page 1, status/control page 2, and additional element status page 10.
- `struct ses_component` stores per-component addressing data, currently a SAS/FCP-related address.
- `ses_enclosure_callbacks` implements enclosure component operations for fault, locate, status, power status, active state, and ID display.
- `ses_interface` is a SCSI class interface that receives add/remove events for SCSI devices.
- `ses_template` is the SCSI driver with `ses_probe()` for `TYPE_ENCLOSURE` devices.

## Control flow

Module init registers the class interface and then the SCSI driver. `ses_probe()` accepts only `TYPE_ENCLOSURE` devices for the driver binding message. Independently, `ses_intf_add()` runs for SCSI device additions. Non-enclosure devices are matched against existing enclosures by SAS address. Enclosure devices read diagnostic page 1 to count element types and device/array-device components, optionally read page 2 for status/control support, optionally read page 10 for additional element status, allocate enclosure components, register an enclosure device, process descriptor page 7 names, process page 10 addresses, and then match existing LUN 0 devices to slots.

Component getters refresh page 2 and decode status bits. Setters read the current descriptor, initialize a control descriptor, modify the relevant bit, set the SELECT bit, and send page 2 back with SEND DIAGNOSTIC. Removal either detaches a non-enclosure component from any enclosure or unregisters an enclosure and frees cached SES pages and component scratch storage.

## Dependencies

The driver depends on the Linux enclosure class, SCSI command execution, SCSI driver/interface registration, SCSI diagnostic commands, SCSI failure retry definitions, unaligned accessors, and SAS transport helpers (`scsi_transport_sas.h`) for address matching.

## Integration points

The SCSI core calls `ses_probe()` through `ses_template` and calls `ses_intf_add()`/`ses_intf_remove()` through the class interface. The enclosure class calls `ses_enclosure_callbacks` for sysfs component operations. SAS transport integration provides addresses used to bind block devices to enclosure slots. Userspace observes enclosure devices and component attributes through the enclosure sysfs class.

## Risks

Diagnostic page parsing is length-sensitive. Page 7 and page 10 are optional and can be malformed; the code has bounds checks but falls back to simple population when descriptor reads fail. Page 2 may be absent, in which case setters fail and getters report default values. Component matching currently handles SAS and limited FCP descriptor details, with comments noting missing protocol coverage. Control writes clear most page 2 descriptors and select only the target descriptor, so correctness depends on preserving the right status bits in `init_device_slot_control()`.

## Test/build signals

Build signals include successful registration of the SES SCSI driver and class interface with enclosure and SAS transport support. Runtime signals include enclosure attach logs, successful reads of diagnostic pages 1/2/7/10 where available, creation of enclosure components with names and IDs, sysfs fault/locate/power controls changing page 2 state, SAS devices being linked to slots, and clean freeing/unregistering on SCSI device removal.
