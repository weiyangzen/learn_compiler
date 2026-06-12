# Research: sources/linux/include/media/dvb_ca_en50221.h

## Purpose
This header defines the generic DVB Conditional Access interface for EN50221 Common Interface modules. It provides slot operation callbacks, IRQ reporting helpers, and initialization/release APIs.

## Important APIs/Data Structures
- `DVB_CA_EN50221_POLL_*` macros describe CAM presence/change/ready poll bits.
- `DVB_CA_EN50221_FLAG_IRQ_*` macros describe interrupt capabilities for CAM change, FR, and DA events.
- `DVB_CA_EN50221_CAMCHANGE_*` macros describe CAM insertion/removal.
- `struct dvb_ca_en50221` contains owner, attribute-memory accessors, CAM-control accessors, block-mode data accessors, slot reset/shutdown/TS-enable callbacks, optional poll status callback, driver data, and private core data.
- `dvb_ca_en50221_camchange_irq()`, `dvb_ca_en50221_camready_irq()`, and `dvb_ca_en50221_frda_irq()` report hardware IRQ events.
- `dvb_ca_en50221_init()` and `dvb_ca_en50221_release()` manage the CA device.

## Control Flow
A hardware driver fills `dvb_ca_en50221` callbacks, calls init with adapter, flags, and slot count, and then reports CAM IRQ or poll status events. The CA core calls the hardware callbacks to access attribute memory, control registers, data buffers, and slot control operations. Release tears down the registered CA device.

## Dependencies
The header includes list support, DVB CA UAPI definitions, and `media/dvbdev.h` for DVB adapter/device integration.

## Integration Points
It connects CA-capable DVB adapters or bridge chips to the generic `/dev/dvb/.../caX` userspace interface. It also integrates with demux paths when `slot_ts_enable` allows transport stream data through a CAM.

## Risks
The callback note permits concurrent calls for different slots but not the same slot, so multi-slot hardware needs correct locking. Attribute/control address spaces and block data paths must match EN50221 timing and status rules. Incorrect IRQ flags can leave the core waiting for events that are only pollable or vice versa.

## Test/Build Signals
Tests should initialize/release CA with representative slot counts, insert/remove CAMs, read/write attribute memory and control registers, transfer block data, enable TS path, and exercise IRQ and polling modes.
