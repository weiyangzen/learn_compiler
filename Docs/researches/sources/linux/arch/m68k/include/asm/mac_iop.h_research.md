# Research: sources/linux/arch/m68k/include/asm/mac_iop.h

## Purpose
Defines the mailbox-style interface and MMIO layout for Macintosh I/O Processors that manage SCC and ISM functions on some systems.

## Important APIs/Data Structures
- Publishes IOP base addresses, status/control bits, channel/message constants, and RAM offsets for send/receive state.
- Defines `struct mac_iop` for direct register access and `struct iop_msg` for in-kernel message tracking.
- Exports messaging APIs such as `iop_listen()`, `iop_send_message()`, `iop_complete_message()`, firmware upload/download helpers, and interrupt registration hooks.

## Control Flow
- Kernel clients register listeners per IOP/channel, queue messages via `iop_send_message()`, and receive completion callbacks through the `handler` in `struct iop_msg`.
- Lower-level code uses the `mac_iop` register model to manipulate shared RAM, bypass mode, and IOP interrupt handshakes.

## Dependencies
- Depends on Mac-specific hardware detection and IOP interrupt plumbing.

## Integration Points
- Bridges Macintosh SCC/floppy or related subsystems to auxiliary controller firmware rather than directly to hardware registers.
- The header couples interrupt handling, firmware transport, and message queue management under a single interface.

## Risks
- Message protocol correctness depends on firmware behavior that is not documented here.
- Shared-RAM and callback-driven messaging can deadlock or stall if channel states are mishandled.

## Test/Build Signals
- Build signal is successful Mac IOP support and link resolution of the exported APIs.
- Runtime validation includes message round trips, unsolicited message handling, and code upload/compare workflows on IOP-equipped Macs.
