# Research: sources/linux/drivers/media/usb/dvb-usb/cinergyT2.h

## Purpose
This header defines the shared Cinergy T2 driver protocol contract: debug macros, endpoint-1 command IDs, packed firmware message layouts, driver name, and frontend attach prototype.

## Important APIs/data structures
- `DRIVER_NAME` names the frontend and device.
- `dvb_usb_cinergyt2_debug` plus `deb_*` macros provide categorized logging.
- `enum cinergyt2_ep1_cmd` lists endpoint-1 commands for PID setup, stream control, tuning, status, scan, remote events, sleep, and firmware version.
- `struct dvbt_get_status_msg` models the packed tuner-status response, including frequency, bandwidth, TPS, gain, SNR, BER-like counters, uncorrected blocks, and lock bits.
- `struct dvbt_set_parameters_msg` models the packed tuning command.
- `cinergyt2_fe_attach()` is declared for the core file.

## Control flow
The header has no executable control flow. Its command IDs and packed structures are consumed by `cinergyT2-core.c` and `cinergyT2-fe.c` to build endpoint-1 USB messages and interpret firmware responses.

## Dependencies
It includes `<linux/usb/input.h>` for input key definitions used by the core remote table and `dvb-usb.h` for DVB USB framework types, logging, and frontend integration.

## Integration points
This is the local bridge between the Cinergy T2 core and frontend files. It also defines the firmware-facing ABI for endpoint-1 control transfers, so both tuning and status paths depend on its exact structure layout.

## Risks
- The packed message structures mix endian-annotated and plain integer fields; users must apply conversions consistently.
- Any change to enum values or structure packing can break firmware communication.
- Several debug categories are defined even if not heavily used, so category documentation can drift from actual call sites.

## Test/build signals
Compilation of both Cinergy T2 translation units validates the declarations. Runtime validation is successful endpoint-1 command exchange: firmware version, stream control, tuning, status, sleep, and remote-event messages must match the layouts defined here.
