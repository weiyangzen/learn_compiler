# Research: sources/linux/drivers/media/pci/bt8xx/dst_common.h

## Purpose
Shared DST frontend/CA contract defining device types, feature flags, tuner IDs, GPIO/communication constants, `struct dst_state`, and exported communication/frontend attachment APIs.

## Important APIs/Data Structures
Defines delay modes, DST delivery-system IDs, transport/firmware capability flags, CA/card capability flags, tuner type flags, RDC GPIO bits, ACK/reply constants, and `FIXED_COMM`. `struct dst_state` is the central DST runtime object with I2C and bt878 handles, config, embedded `dvb_frontend`, tune command/reply buffers, frontend properties, decoded signal state, feature strings, mutex, and optional CA device. Also defines `struct tuner_types`, `struct dst_types`, and `struct dst_config`.

## Control Flow
No runtime flow in the header. The function declarations describe the shared sequence used by DST and CA code: reset/init communication, write/read ASIC commands, recover or bail out after errors, compute checksums, attach frontend, and attach CA device.

## Dependencies
Includes DVB frontend types, Linux device/mutex types, `bt878.h`, and `dst_ca.h`. It is consumed by `dst.c` and `dst_ca.c`.

## Integration Points
The bt8xx DVB attach path allocates/fills `struct dst_state` and calls `dst_attach()`. CA support uses the same state and communication helpers through `dst_ca_attach()`. The `dst_config.demod_address` field connects board configuration to I2C command transfers.

## Risks
Feature flags are dense bitmasks with overlapping numeric ranges for type flags and hardware capabilities; mixing the two fields can silently misconfigure boards. `struct dst_state` contains fixed-size buffers and short strings used by firmware probing, so length assumptions in `dst.c` and `dst_ca.c` must stay aligned. The header exposes many helpers as global symbols, increasing ABI pressure within the media driver set.

## Test/Build Signals
Build signals are successful compilation of DST frontend and CA files plus any bt8xx DVB caller. Runtime validation includes correct state initialization before `dst_attach()`, mutex use around shared command buffers, valid checksum handling, and CA attach only when feature flags indicate support.
