# Research: sources/linux/drivers/media/firewire/firedtv.h

## Purpose
Defines the shared state, model types, tuner-status layout, and cross-file function declarations for the FireDTV driver.

## Important APIs/Data Structures
- `struct firedtv_tuner_status` maps AV/C tuner status descriptor fields into bitfields and scalar values used by frontend and CI code.
- `enum model_type` distinguishes unknown, DVB-S, DVB-C, DVB-T, and DVB-S2 models.
- `struct firedtv` is the central device state containing DVB adapter/demux/frontend/net/CA objects, AV/C synchronization, remote-control work, FireWire stream context, DiSEqC state, PID filters, and AV/C buffers.
- Prototypes connect `firedtv-avc.c`, `firedtv-ci.c`, `firedtv-dvb.c`, `firedtv-fe.c`, `firedtv-fw.c`, and optional `firedtv-rc.c`.

## Control Flow
The header itself has no runtime flow. It lets the FireWire probe path allocate a single `struct firedtv` and pass it through AV/C, DVB, frontend, CA, transport, and RC layers.

## Dependencies
Includes Linux list, mutex, waitqueue, workqueue, DVB, demux, DVB net, frontend, and device headers. RC prototypes are compiled as real declarations only under `CONFIG_DVB_FIREDTV_INPUT`; otherwise inline no-op stubs are used.

## Integration Points
This is the subsystem contract: all listed FireDTV source files share this structure and the declared helper functions. DVB callbacks use `firedtv` through demux private pointers and frontend `sec_priv`.

## Risks
The central state is shared across interrupt-like FireWire callbacks, workqueues, DVB userspace operations, and module removal. Correct locking through `avc_mutex`, `demux_mutex`, waitqueues, and list spinlocks is critical.

## Test/Build Signals
Build both with and without `CONFIG_DVB_FIREDTV_INPUT` to validate stubs and declarations. Runtime tests should probe a model, register DVB devices, tune, start feeds, handle AV/C responses, and remove the device without use-after-free.
