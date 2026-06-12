# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-context.c

## Purpose
Manages PVRUSB2 device contexts and user channels. It provides a driver-global context thread for deferred initialization/notification, tracks lifetime through disconnect, arbitrates shared stream ownership, and coordinates input restrictions among channels.

## Important APIs/Data Structures
- Global existence and notify linked lists track `struct pvr2_context` instances.
- `pvr2_context_thread_func()` processes deferred initialization and checks.
- `pvr2_context_create()`, `pvr2_context_disconnect()`, `pvr2_context_global_init()`, and `pvr2_context_global_done()` manage context lifecycle.
- Channel APIs include `pvr2_channel_init()`, `pvr2_channel_done()`, `pvr2_channel_limit_inputs()`, `pvr2_channel_claim_stream()`, and `pvr2_channel_create_mpeg_stream()`.

## Control Flow
Creation adds a context to the global existence list, creates hardware state, and schedules notification. The context thread initializes hardware in process context, calls setup hooks, invokes channel check callbacks, and destroys disconnected contexts after all channels are gone. Channel input limits are intersected and committed to hardware; stream claiming enforces single ownership of a `pvr2_context_stream`.

## Dependencies
Uses kthreads, waitqueues, mutexes, PVRUSB2 hardware APIs, stream APIs, and `pvrusb2-ioread` for MPEG read stream setup.

## Integration Points
Used by V4L2, sysfs, and DVB frontends to share one hardware instance safely. `pvr2_dvb.c` relies on channel input limiting and stream claiming.

## Risks
Global-thread shutdown waits for all contexts to disappear; leaked channels can block cleanup. Correct locking around context mutex and global mutex is essential. Destroy is deferred and depends on notify callbacks firing after disconnect.

## Test/Build Signals
Runtime validation includes connect/init, multiple channels, stream claim contention returning `-EBUSY`, input-mask intersection, disconnect while channels exist, and module unload waiting for context cleanup.
