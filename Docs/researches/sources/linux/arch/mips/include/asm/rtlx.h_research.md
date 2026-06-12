# Research: sources/linux/arch/mips/include/asm/rtlx.h

## Purpose
This header defines the Linux side of the RTLX communication channel used between MIPS VPE contexts, typically Linux on one VPE and a service processor or secondary runtime on another.

## Important APIs/Data Structures
Important APIs are lifecycle hooks `rtlx_starting()` and `rtlx_stopping()`, channel operations `rtlx_open()`, `rtlx_release()`, `rtlx_read()`, `rtlx_write()`, `rtlx_read_poll()`, and `rtlx_write_poll()`, and module entry points `rtlx_module_init()` and `rtlx_module_exit()`. Important structures are `struct chan_waitqueues`, `struct rtlx_channel`, and `struct rtlx_info`. Constants define the channel count, buffer size, and special channels such as `RTLX_CHANNEL_STDIO`.

## Control Flow
The intended flow is stateful. A VPE startup notifies RTLX, shared channel metadata becomes available through the global `rtlx` pointer, user-facing operations open a channel, perform blocking or polled reads/writes against the ring-buffer indices in `rtlx_channel`, and finally release the channel. Wait queues and the per-channel mutex coordinate access and sleep/wakeup behavior between Linux and the remote side.

## Dependencies
The header depends on IRQ-related declarations via `<irq.h>` and on kernel types like `wait_queue_head_t`, `atomic_t`, `mutex`, `ssize_t`, `__user`, `file_operations`, and `vpe_notifications` that are expected to be visible through broader include context.

## Integration Points
RTLX integrates VPE management, file operations, and interrupt-driven inter-runtime messaging. The exported `rtlx_fops`, `rtlx_notify`, and `aprp_hook` show that it plugs into both device-file exposure and lower-level VPE/firmware coordination.

## Risks
The main risks are synchronization and shared-memory protocol correctness. The header exposes raw read/write indices and state fields for both Linux and remote participants, so producer/consumer mismatches or state-transition bugs could deadlock channels or corrupt data.

## Test/Build Signals
Build signals include successful compilation of the module and its file-operations integration. Runtime signals would include successful open/read/write on the exported channels, correct poll behavior, and clean VPE start/stop sequencing.
