# Research: sources/linux/drivers/media/dvb-core/dmxdev.c

## Purpose
`dmxdev.c` implements the DVB demultiplexer and DVR character device interface. It manages demux filter allocation, section and PES feed setup, ringbuffer-backed reads, optional vb2 mmap buffering, DVR write/read behavior, file operations, ioctls, polling, and device registration/release.

## Important APIs/Data Structures
- Exported APIs are `dvb_dmxdev_init()` and `dvb_dmxdev_release()`.
- Primary objects are `struct dmxdev`, `struct dmxdev_filter`, `struct dmxdev_feed`, `struct dmx_demux`, `struct dmx_section_feed`, `struct dmx_ts_feed`, `struct dvb_ringbuffer`, and optional `struct dvb_vb2_ctx`.
- Static file-operation tables are `dvb_demux_fops` and `dvb_dvr_fops`; static device templates are `dvbdev_demux` and `dvbdev_dvr`.
- Filter states include free, allocated, set, go, done, and timed-out states tracked under the dmxdev spinlock.
- Buffer paths are split between per-filter `dmxdevfilter->buffer`, shared `dmxdev->dvr_buffer`, and optional vb2 contexts for demux filters and DVR.

## Control Flow
- `dvb_dmxdev_init()` opens the demux, allocates the filter array with `vmalloc_array`, initializes mutex/spinlock state, marks filters free, registers demux and DVR DVB devices, and initializes the DVR ringbuffer.
- Opening `/dev/dvb/.../demux` finds a free filter slot, initializes per-filter mutex/timer/ringbuffer/vb2 context, marks it allocated, and increments device users.
- Opening `/dev/dvb/.../dvr` decides whether a ringbuffer is needed based on access mode and duplex/mmap capability, allocates DVR buffer memory for read/mmap, optionally initializes DVR vb2 context, and for write mode switches the demux frontend to `DMX_MEMORY_FE`.
- Section and TS callbacks write incoming data into either vb2 buffers when streaming or ringbuffers otherwise. Errors are stored in the target buffer and readers are woken.
- `DMX_SET_FILTER` configures section filtering, copies/inverts filter mode, and optionally starts immediately. `DMX_SET_PES_FILTER` configures PES/TS filtering, initializes a PID feed list, adds the initial PID, and optionally starts.
- `dvb_dmxdev_filter_start()` allocates ringbuffer memory if needed, flushes it, then creates/reuses section feeds or allocates TS feeds and starts hardware/software filtering.
- `dvb_dmxdev_filter_stop()` stops active section or PES feeds, releases filters/feeds, restarts another section feed with the same PID when needed, and flushes ringbuffer state.
- Read paths use `dvb_dmxdev_buffer_read()` for blocking/nonblocking ringbuffer reads. Section reads first assemble a 3-byte section header to determine remaining section size.
- Ioctl paths are mediated by `dvb_usercopy()`. Demux ioctls handle start/stop/filter setup/buffer size/PID/STC plus optional `DMX_REQBUFS`, `QUERYBUF`, `EXPBUF`, `QBUF`, and `DQBUF` vb2 operations. DVR ioctls support buffer sizing and the same optional vb2 operations.
- Poll returns vb2 poll masks when vb2 streaming is active; otherwise it reports ringbuffer data/error readiness or DVR write readiness.
- Release paths stop vb2 streaming, release vb2 contexts, stop/reset filters, free ringbuffer memory, restore DVR frontend state, update user counts, and wake device release waiters.
- `dvb_dmxdev_release()` marks exit, waits for open demux/DVR users to drain, unregisters both devices, frees filters, and closes the underlying demux.

## Dependencies
- Uses Linux scheduler, spinlock, slab/vmalloc, module, poll, ioctl, waitqueue, and uaccess APIs.
- Depends on `<media/dmxdev.h>` for DVB demux device structures and `<media/dvb_vb2.h>` for optional mmap/vb2 buffering.
- Relies on DVB core services such as `dvb_register_device`, `dvb_unregister_device`, `dvb_usercopy`, demux feed allocation/release callbacks, frontend connect/disconnect, and `dvb_ringbuffer_*`.
- `CONFIG_DVB_MMAP` gates vb2 mmap ioctls and mmap file operations.

## Integration Points
- `videobuf2-dvb.c` calls `dvb_dmxdev_init()` while registering frontend demux support.
- The DVB core Makefile always links `dmxdev.o`; optional `dvb_vb2.o` is linked when `CONFIG_DVB_MMAP` enables the vb2 paths used here.
- Userspace interacts through DVB demux and DVR device nodes using read/write, poll, mmap, and `DMX_*` ioctls.
- Demux drivers provide the `struct dmx_demux` callbacks used here: open/close, allocate/release section and TS feeds, frontend management, write, STC, and PES PID queries.

## Risks
- Locking spans `dmxdev->mutex`, per-filter mutexes, and `dmxdev->lock`; incorrect ordering can deadlock. A comment notes that vb2 blocking waits can unlock only one mutex, leaving a known awkward demux-filter locking limitation.
- Ringbuffer memory is swapped/freed under spinlock with users awakened asynchronously. Data pointers are nulled before free, but callbacks and readers must tolerate missing buffers.
- Buffer overflow in callbacks sets `buffer.error` and wakes readers; clients must handle `-EOVERFLOW` and flushed state.
- DVR write mode temporarily reconnects the demux frontend to memory input and must restore the original frontend on release.
- Optional vb2 mmap paths start streaming on first successful QBUF; release must stream off and release contexts to avoid pinned buffers.
- Section feed sharing by PID means stopping one filter may need to restart another filter on the same feed; mistakes can drop section delivery.
- `dvb_dmxdev_release()` waits for users to drain after setting `exit`; open file operations must wake the device wait queues correctly.

## Test/Build Signals
- Build without `CONFIG_DVB_MMAP` should compile only ringbuffer read/write paths and omit mmap/ioctl vb2 cases. Build with it enabled should link `dvb_vb2.o` and expose mmap-capable demux/DVR operations.
- Runtime coverage should include demux open exhaustion, DVR read/write open modes, duplex behavior, buffer resize before/after start, section filter timeout/oneshot, PES add/remove PID, ringbuffer overflow, poll readiness, DVR frontend restore, and device release while files are open.
- Mmap-specific tests should exercise `DMX_REQBUFS`, `QUERYBUF`, `QBUF` auto stream-on, `DQBUF`, `EXPBUF`, mmap, and release while streaming for both demux filter and DVR contexts.
