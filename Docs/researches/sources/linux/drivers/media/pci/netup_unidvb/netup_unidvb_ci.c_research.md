# Research: sources/linux/drivers/media/pci/netup_unidvb/netup_unidvb_ci.c

## Purpose
This file implements Common Interface CAM support for the NetUP Universal Dual DVB-CI PCIe card. It exposes two CI slots to the DVB EN50221 layer, maps each slot's attribute/control memory into BAR1, and handles CI status/reset/bypass control through BAR0 registers.

## Important APIs/Data Structures
- `netup_unidvb_ci_register()` and `netup_unidvb_ci_unregister()` attach and release one CI slot against a `vb2_dvb_frontend` adapter.
- `netup_ci_interrupt()` acknowledges CI interrupt status by clearing the CAM status-change bits.
- `struct netup_ci_state` is populated with slot number, MMIO bases, owning `struct netup_unidvb_dev`, cached status, and `struct dvb_ca_en50221`.
- CAM register constants split slot 0 and slot 1 config, IO, and memory windows and use `CAM1_SHIFT` to address slot 1 bits.

## Control Flow
Registration validates `num`, derives slot-specific BAR1 config and IO pointers, fills EN50221 callbacks, and calls `dvb_ca_en50221_init()`. The DVB CA core then calls the callbacks for slot reset, shutdown, TS enable, status polling, attribute memory access, and CAM control access. Reset asserts `BIT_CAM_RESET` and polls up to five seconds, retrying three times, until `BIT_CAM_READY` appears. TS enable clears `BIT_CAM_BYPASS` so transport stream data flows through the CAM.

## Dependencies
The file depends on `netup_unidvb.h`, Linux MMIO helpers, interrupt and delay helpers, and the DVB CA EN50221 API. It assumes BAR0/BAR1 have already been mapped by the core driver and that the DVB frontend adapter for the slot has already been registered.

## Integration Points
`netup_unidvb_core.c` calls `netup_unidvb_ci_register()` during CI setup and dispatches CI IRQs from the shared PCI interrupt handler to `netup_ci_interrupt()`. The callbacks are consumed by userspace through the DVB CA device created by `dvb_ca_en50221_init()`.

## Risks
Slot validation only accepts slots 0 and 1, so future hardware would need updates. Attribute and control memory accesses use direct byte pointer arithmetic on MMIO windows without bounds checks beyond the DVB CA caller contract. Reset timeout retries are logged only at debug level and return success even if readiness never appears.

## Test/Build Signals
Successful build requires DVB CA support and the NetUP private header definitions. Runtime signals include CI adapter init logs, EN50221 device creation, status polling that reports present/ready bits, and absence of unknown CI interrupt messages from the core IRQ path.
