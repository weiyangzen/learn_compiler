# Research: sources/linux/drivers/media/test-drivers/vidtv/Makefile

## Purpose
This Makefile defines the composite objects that make up the vidtv virtual DVB driver family.

## Important APIs/Data Structures
`dvb-vidtv-tuner-objs` builds the virtual tuner, `dvb-vidtv-demod-objs` builds the virtual demodulator, and `dvb-vidtv-bridge-objs` links the bridge with common helpers, TS/PSI/PES generation, S302M audio generation, channel setup, and muxing. `obj-$(CONFIG_DVB_VIDTV)` includes all three module objects.

## Control Flow
Kbuild evaluates `CONFIG_DVB_VIDTV` and, when enabled, builds the three vidtv modules. The bridge object list is larger because it owns the generated transport stream path and references the common helper modules.

## Dependencies
The Makefile depends on the `DVB_VIDTV` Kconfig symbol and the presence of companion source files in the same directory. It relies on Kbuild composite-object linking to resolve symbols across bridge helper files.

## Integration Points
The split module model matches runtime probing: the bridge uses DVB module helpers to instantiate the demod and tuner modules on its virtual I2C adapter, while the bridge module owns demux and mux registration.

## Risks
Object-list omissions cause link failures or runtime missing functionality. The bridge object list must remain synchronized with headers included by `vidtv_bridge.c`, `vidtv_mux.c`, `vidtv_channel.c`, and `vidtv_pes.c`.

## Test/Build Signals
Expected outputs are `dvb-vidtv-tuner.ko`, `dvb-vidtv-demod.ko`, and `dvb-vidtv-bridge.ko` for modular builds. Loading the bridge should trigger use of the demod and tuner modules and register a DVB adapter.
