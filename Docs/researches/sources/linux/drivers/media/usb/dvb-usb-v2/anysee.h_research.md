# Research: sources/linux/drivers/media/usb/dvb-usb-v2/anysee.h

## Purpose
This header defines the private Anysee USB protocol constants, per-device state, hardware revision IDs, and bridge register addresses used by `anysee.c`.

## Important APIs/data structures
`enum cmd` enumerates Anysee command bytes for I2C, bridge register access, streaming, LED/IR control, hardware info, smartcard, and CI. `struct anysee_state` contains the 64-byte command buffer, sequence counter, hardware ID, one dynamic I2C client slot, frontend ID bit, feature flags for CI and TDA18212, the `dvb_ca_en50221` object, and CAM-ready timing. The `ANYSEE_HW_*` macros map PCB IDs to supported models. `REG_IO*` and `REG_OE*` constants name the bridge I/O and output-enable registers.

## Control Flow
The header does not execute logic itself; its constants drive the runtime switch statements in `anysee_read_config()`, `anysee_frontend_attach()`, `anysee_tuner_attach()`, frontend routing, and CI GPIO control. The long protocol note documents packet formats used by `anysee_ctrl_msg()` and its command-specific wrappers.

## Dependencies
It includes `dvb_usb.h` and `media/dvb_ca_en50221.h`. The state structure assumes dvb-usb-v2 private allocation and EN50221 CI registration by the implementation file.

## Integration Points
Command constants are used to construct bulk-control packets over the core generic bulk endpoints. Hardware IDs connect USB-level probing to frontend/tuner selection. Register constants bridge board routing, LED/IR enablement, and CI slot control to the common mask helpers.

## Risks
The comments document a reverse-engineered protocol with stale previous replies and current replies in separate bulk packets, so sequence handling is fragile. The header tracks only one dynamic I2C client even though multiple frontends may share a tuner by copied ops. Hardware IDs are numeric and require synchronized switch coverage in the implementation.

## Test/Build Signals
Compilation validates the CI and dvb-usb-v2 type dependencies. Runtime validation comes from correct hardware ID logging, successful command replies with sequence/status bytes, correct frontend routing for each `ANYSEE_HW_*` case, and stable CI/IR behavior.
