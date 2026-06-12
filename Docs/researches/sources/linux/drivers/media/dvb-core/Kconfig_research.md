# Research: sources/linux/drivers/media/dvb-core/Kconfig

## Purpose
This Kconfig file defines DVB core feature switches and tunables. It controls optional DVB mmap API support, DVB network support, adapter count limits, dynamic minor allocation, and extra debug logging for demux section loss and ULE networking.

## Important APIs/Data Structures
- `config DVB_MMAP` enables the experimental DVB memory-mapped API and selects `VIDEOBUF2_VMALLOC`.
- `config DVB_NET` enables DVB network support when networking and IPv4 support are available.
- `config DVB_MAX_ADAPTERS` sets the maximum number of DVB/ATSC adapters, defaulting to 16 with range 1 to 255.
- `config DVB_DYNAMIC_MINORS` controls dynamic DVB minor allocation and defaults to enabled.
- `config DVB_DEMUX_SECTION_LOSS_LOG` adds verbose demux section packet-loss logging.
- `config DVB_ULE_DEBUG` adds verbose DVB network ULE debug messages.

## Control Flow
- Kconfig evaluation gates features before compilation. `DVB_MMAP` can only be enabled when `DVB_CORE` is enabled and `VIDEO_DEV` is either built-in or matches `DVB_CORE`; it automatically selects the vmalloc vb2 backend.
- `DVB_NET` defaults to enabled when `NET && INET` are enabled and depends on those plus `DVB_CORE`.
- Adapter count and minor allocation options are available only with `DVB_CORE`.
- Debug logging options are independent booleans under `DVB_CORE` and are off unless explicitly selected.

## Dependencies
- All options depend directly or indirectly on `DVB_CORE`.
- `DVB_MMAP` depends on V4L2 video-device availability and selects `VIDEOBUF2_VMALLOC`, tying DVB mmap to the vb2 vmalloc backend.
- `DVB_NET` depends on Linux networking and INET support.

## Integration Points
- `Makefile` uses `CONFIG_DVB_MMAP` to include `dvb_vb2.o` and `CONFIG_DVB_NET` to include `dvb_net.o` in `dvb-core.o`.
- `dmxdev.c` uses `#ifdef CONFIG_DVB_MMAP` to expose mmap ioctls, mmap file operations, and vb2-backed buffer delivery.
- `videobuf2-vmalloc.c` becomes a required backend when DVB mmap is enabled.
- Demux and network source files use the debug options to compile extra log behavior outside this file.

## Risks
- `DVB_MMAP` is explicitly experimental; enabling it exposes extra ioctls and mmap behavior in `dmxdev.c` that need vb2 queue correctness.
- Increasing `DVB_MAX_ADAPTERS` increases DVB subsystem memory usage even when fewer adapters exist.
- Dynamic minors require userspace device-node management, typically udev.
- Debug options can produce very verbose logs and should not be enabled for normal deployments.

## Test/Build Signals
- Build matrix should cover `DVB_CORE` with and without `DVB_MMAP`, with and without `DVB_NET`, and built-in/module combinations constrained by the `VIDEO_DEV` dependency.
- With `DVB_MMAP=y`, `dvb_vb2.o` and `VIDEOBUF2_VMALLOC` should be present and demux/DVR mmap ioctls should compile.
- With `DVB_NET=n`, `dvb_net.o` should be absent from `dvb-core.o`.
- Config validation should verify `DVB_MAX_ADAPTERS` range enforcement and dynamic minor defaults.
