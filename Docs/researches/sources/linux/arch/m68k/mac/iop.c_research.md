# Research: sources/linux/arch/m68k/mac/iop.c

## Purpose
This file implements the Macintosh I/O Processor manager for systems that use 6502-based IOP chips to handle SCC and ADB/SWIM functionality, notably the IIfx and some Quadras.

## Important APIs/Data Structures
Important globals are `iop_scc_present`, `iop_ism_present`, `iop_base[]`, `iop_msg_pool[]`, `iop_send_queue[][]`, and `iop_listeners[][]`. The local `struct listener` pairs device names with channel handlers. Public APIs include `iop_init()`, `iop_register_interrupts()`, `iop_listen()`, `iop_send_message()`, `iop_complete_message()`, `iop_upload_code()`, `iop_download_code()`, `iop_compare_code()`, `iop_ism_irq()`, and `iop_ism_irq_poll()`.

## Control Flow
`iop_init()` decides whether SCC and/or ISM IOPs are present based on `macintosh_config`, selects fixed MMIO bases, starts the ISM IOP, clears its alive flag, and resets message pools and listener tables. `iop_register_interrupts()` binds the ISM interrupt to either `IRQ_MAC_ADB` or `IRQ_VIA2_0` depending on model and probes liveness. Message sending uses `iop_get_unused_msg()` to allocate a pool entry, queues it per `(iop, channel)`, and immediately writes it to hardware if the channel is idle. `iop_ism_irq()` is the central dispatcher: it loops while INT0/INT1 status bits remain set, scanning send states for `IOP_MSG_COMPLETE` and receive states for `IOP_MSG_NEW`, then calling `iop_handle_send()` or `iop_handle_recv()`. Unsolicited receive messages either go to a registered channel listener or are auto-completed with a zero reply.

## Dependencies
This code depends on `macintosh_config`, Mac IOP register definitions, IRQ infrastructure, and higher-level clients that know per-channel message formats. It also relies on the fixed shared-memory protocol layout (`IOP_ADDR_SEND_MSG`, `IOP_ADDR_RECV_MSG`, state bytes, and channel count constants) from `<asm/mac_iop.h>`.

## Integration Points
`config.c` initializes the subsystem, `macints.c` calls `iop_register_interrupts()`, and ADB/SWIM or SCC-related drivers can register listeners and send messages through this layer. The ISM interrupt path is additionally remapped by `oss.c` on IIfx hardware.

## Risks
The file’s own comments note incomplete error handling and uncertainty about protocol details. `iop_handle_recv()` assumes `iop_get_unused_msg()` succeeds and dereferences the returned pointer immediately, so pool exhaustion would be dangerous. Handlers run in interrupt context and must call `iop_complete_message()` promptly or the IOP channel can stall. Hardware liveness is only checked opportunistically.

## Test/Build Signals
Build signal: successful linkage of exported IOP APIs and resolution of Mac IOP constants. Runtime signals include controller detection logs, successful IRQ registration, channel traffic completing through `MSG_COMPLETE`, and working ADB/SCC behavior on IOP-based Macs.
