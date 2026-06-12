# Research: sources/linux/include/video/hecubafb.h

## Purpose
`hecubafb.h` defines the board/controller interface for the Hecuba framebuffer driver and its Apollo e-paper display controller commands. It separates generic framebuffer logic from board-specific GPIO/data/acknowledgement operations.

## Important APIs/Data Structures
Apollo command constants include `APOLLO_START_NEW_IMG`, `APOLLO_STOP_IMG_DATA`, `APOLLO_DISPLAY_IMG`, `APOLLO_ERASE_DISPLAY`, and `APOLLO_INIT_DISPLAY`. Hecuba interface bit constants describe wakeup, data strobe, read/write, command/data, and ack lines. `struct hecubafb_par` stores the `fb_info`, selected `hecuba_board`, and generic `send_command`/`send_data` callbacks. `struct hecuba_board` is the board contract: module owner, remove hook, control/data setters, ack waiter, and initialization hook.

## Control Flow
The generic driver owns a `hecubafb_par` and calls the board `init()` hook to prepare IO. Command/data writes flow through `send_command()` and `send_data()`, which in turn depend on the board's `set_ctl()` and `set_data()` behavior. Transfers synchronize through `wait_for_ack()`, whose `clear` argument distinguishes waiting for ack high from waiting for ack low. Removal flows through the board `remove()` hook.

## Dependencies
The structures refer to `struct fb_info` and `struct module`, so the including C file must provide Linux framebuffer and module declarations. This header does not include those dependencies directly.

## Integration Points
Board files integrate by filling `struct hecuba_board`. The framebuffer driver integrates by storing board callbacks in `struct hecubafb_par` and issuing Apollo commands through the abstracted send helpers. Ack handling is the main handshake point between generic display updates and board-level electrical signaling.

## Risks
The ack contract is timing-sensitive and only documented in a comment; an inverted or non-blocking implementation can corrupt transfers. The header does not type-enforce command/data sequencing. Callback pointers are mandatory in practice but not protected by inline wrappers, so missing hooks can cause null dereferences.

## Test/Build Signals
Build signals are successful compilation of Hecuba framebuffer and board implementations against the callback signatures. Runtime signals include correct init, image transfer, erase/display commands, and reliable ack transitions under both polling and interrupt-driven board implementations.
