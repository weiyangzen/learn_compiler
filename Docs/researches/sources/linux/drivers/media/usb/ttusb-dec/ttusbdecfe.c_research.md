# Research: sources/linux/drivers/media/usb/ttusb-dec/ttusbdecfe.c

## Purpose
Companion DVB frontend shim for TTUSB DEC devices. It exposes DVB-T and DVB-S frontend operations while delegating actual tuning, DiSEqC, tone, voltage, and status commands to the USB DEC controller through a callback.

## Important APIs/Data Structures
- `struct ttusbdecfe_state` holds the `dvb_frontend`, frontend type, and `ttusbdecfe_config`.
- `ttusbdecfe_dvbt_attach` and `ttusbdecfe_dvbs_attach` allocate state and return configured frontends.
- Operation callbacks include DVB-T/S status reading, frontend tuning, tune settings, DiSEqC send, tone, voltage, and release.
- `ttusbdecfe_dvbt_ops` and `ttusbdecfe_dvbs_ops` define capabilities and callback tables.

## Control Flow
Attach copies the caller-supplied config and frontend ops into new state. DVB core calls the ops; each operation builds DEC-specific command bytes and invokes `config->send_command`. Release frees the state. DVB-S tuning computes LNB local-oscillator behavior using high/low LOF constants.

## Dependencies
Depends on DVB frontend APIs and local `ttusbdecfe.h`. It requires the parent DEC driver to supply a working `send_command` callback in the config.

## Integration Points
Used by `ttusb_dec.c` during DVB initialization. It provides the frontend object registered with the DVB adapter while leaving all USB transport details in the parent driver.

## Risks
There is no independent hardware access; every op depends on callback correctness and DEC firmware command compatibility. Capability tables must match what the DEC models actually support. Tuning math for DVB-S LOF selection affects satellite lock behavior.

## Test/Build Signals
Build should export/resolve the attach functions with the DEC driver. Runtime signals include successful frontend registration, status reads returning lock/signal state, DVB-T and DVB-S tuning commands accepted by firmware, and clean frontend release on disconnect.
