# Research: sources/linux/drivers/net/arcnet/arcdevice.h

## Purpose
This header defines shared ARCnet constants, debug helpers, protocol callback contracts, per-device private state, exported core APIs, and register I/O wrappers used by ARCnet protocol and chipset drivers.

## Important APIs/Data Structures
- Debug flags, `BUGLVL()`, `arc_printk()`, `arc_cont()`, and `TIME()` control diagnostic output.
- ARCnet hardware constants define status flags, commands, reset timing, MTU/MinTU/XMTU limits, and feature flags.
- `struct ArcProto` is the encapsulation driver interface.
- `struct arcnet_local` is the private netdevice state containing locks, buffers, timers/work items, protocol state, LED triggers, and hardware callbacks.
- Exported declarations include `alloc_arcdev()`, `free_arcdev()`, `arcnet_open()`, `arcnet_close()`, `arcnet_send_packet()`, `arcnet_timeout()`, and `arcnet_interrupt()`.

## Control Flow
The header itself has no runtime control flow, but its inline `arcnet_set_addr()` sets a one-byte ARCnet station address. Macros wrap debug conditionals and I/O access so compiled code conditionally emits logging/timing or performs bus-aligned I/O.

## Dependencies
It depends on ARCnet UAPI packet structures from `<linux/if_arcnet.h>`, kernel interrupt/workqueue APIs, architecture timing cycles, and port/MMIO primitives.

## Integration Points
Every ARCnet file in this group includes this header. Protocol modules implement `struct ArcProto`, hardware drivers fill `arcnet_local.hw`, and the core exports the declared functions for chipset/protocol modules.

## Risks
`arcnet_local` is the shared ABI between ARCnet core and hardware drivers within the kernel tree, so field semantics must stay synchronized. Debug macros can compile out branches based on `ARCNET_DEBUG_MAX`, hiding code from normal builds. Register wrappers depend on `BUS_ALIGN`, which varies for specific platform configs.

## Test/Build Signals
Header correctness is tested by compiling all ARCnet protocol and hardware modules. Runtime signals include debug output controlled by the `arcnet_debug` module parameter and correct behavior of I/O wrappers on IO-mapped and MMIO hardware.
