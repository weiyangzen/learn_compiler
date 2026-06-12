# Research: sources/linux/include/linux/pl320-ipc.h

## Purpose
Declares the public interface for PL320 IPC transmission and notifier registration.

## Important APIs/Data Structures
Exports `pl320_ipc_transmit(u32 *data)`, `pl320_ipc_register_notifier(struct notifier_block *nb)`, and `pl320_ipc_unregister_notifier(struct notifier_block *nb)`.

## Control Flow
Callers transmit a data pointer through the IPC driver and register notifier blocks to receive IPC-related events. Unregistration removes the notifier callback from the event path.

## Dependencies
The prototypes rely on `u32` and `struct notifier_block` being known through the including translation unit.

## Integration Points
Used by platform code or drivers that communicate through ARM PL320-style IPC and Linux notifier chains.

## Risks
This header has no include guard or explicit includes, so it depends on include ordering. The transmit API exposes only a raw `u32 *`, leaving size and ownership expectations to the implementation.

## Test/Build Signals
Build users should include the needed type headers before this file. Runtime validation should cover transmit success/failure and notifier register/unregister lifetimes.
