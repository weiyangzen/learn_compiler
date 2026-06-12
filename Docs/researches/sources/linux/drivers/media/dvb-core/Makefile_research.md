# Research: sources/linux/drivers/media/dvb-core/Makefile

## Purpose
This Makefile defines how the DVB core object is assembled. It conditionally includes DVB networking and DVB vb2 mmap support objects, then links the DVB subsystem core sources into `dvb-core.o` when `CONFIG_DVB_CORE` is enabled.

## Important APIs/Data Structures
- `dvb-net-$(CONFIG_DVB_NET) := dvb_net.o` conditionally adds network support.
- `dvb-vb2-$(CONFIG_DVB_MMAP) := dvb_vb2.o` conditionally adds DVB vb2 mmap support.
- `dvb-core-objs` lists the component objects: `dvbdev.o`, `dmxdev.o`, `dvb_demux.o`, `dvb_ca_en50221.o`, `dvb_frontend.o`, conditional network object, `dvb_ringbuffer.o`, and conditional vb2 object.
- `obj-$(CONFIG_DVB_CORE) += dvb-core.o` emits the composite object only when DVB core is selected.

## Control Flow
- Kbuild expands the conditional variables based on the resolved Kconfig symbols.
- The composite `dvb-core.o` always contains device registration, demux device, software demux, CA EN50221, frontend, and ringbuffer support when `CONFIG_DVB_CORE` is enabled.
- Optional `dvb_net.o` and `dvb_vb2.o` are appended only when their corresponding symbols are enabled.

## Dependencies
- Depends on Kconfig symbols `CONFIG_DVB_CORE`, `CONFIG_DVB_NET`, and `CONFIG_DVB_MMAP`.
- The conditional `dvb_vb2.o` path relies on `DVB_MMAP` selecting `VIDEOBUF2_VMALLOC`.
- Source-level dependencies are resolved by the listed objects, especially `dmxdev.o` using ringbuffer and optional vb2 APIs.

## Integration Points
- `dmxdev.c` is always part of `dvb-core.o`; its mmap code compiles conditionally with `CONFIG_DVB_MMAP`.
- `dvb_ringbuffer.o` is always linked, supporting both demux and DVR buffered read paths.
- `dvb_net.o` links network protocol support when `DVB_NET` is configured.
- `dvb_vb2.o` supplies the DVB-specific vb2 context used by `dmxdev.c` mmap ioctls when `DVB_MMAP` is configured.

## Risks
- Missing `dvb_vb2.o` when `CONFIG_DVB_MMAP=y` would break `dmxdev.c` mmap symbol resolution; this Makefile explicitly guards that path.
- Because `dmxdev.o` is unconditional, source-level `#ifdef CONFIG_DVB_MMAP` boundaries must remain correct to avoid unresolved vb2 references when mmap support is off.
- Optional object ordering can matter for composite symbol availability during link; the current list places core support and ringbuffer in the same composite object.

## Test/Build Signals
- Build `CONFIG_DVB_CORE=m/y` and confirm `dvb-core.o` includes the base objects.
- Build with `CONFIG_DVB_NET=y` and verify `dvb_net.o` appears in the composite; build with it disabled and verify it is omitted.
- Build with `CONFIG_DVB_MMAP=y` and verify `dvb_vb2.o` appears and `dmxdev.c` mmap/ioctl paths link.
- A no-DVB build should not emit `dvb-core.o`.
