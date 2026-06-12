# Research: sources/linux/drivers/staging/nvec/nvec.h

## Purpose
Defines the shared NVEC transport contract used by the parent EC driver and its child function drivers.

## Important APIs/Data Structures
Constants include `NVEC_POOL_SIZE` and `NVEC_MSG_SIZE`. `enum nvec_event_size` describes event length encoding; `enum nvec_msg_type` defines EC message classes such as system, battery, keyboard, PS/2, control, and event types. `struct nvec_msg` represents one pooled message. `struct nvec_chip` stores all parent transport state.

## Control Flow
The header has no executable flow. Child drivers call declared write, notifier, and message-free APIs; the parent implements them in `nvec.c`.

## Dependencies
Includes core kernel primitives for atomics, clocks, completions, lists, mutexes, notifiers, reset controls, spinlocks, and workqueues.

## Integration Points
This is the ABI between `nvec.c` and children `nvec_kbd.c`, `nvec_ps2.c`, `nvec_power.c`, and `nvec_paz00.c`.

## Risks
Changing enum values or message layout breaks EC protocol interpretation across all children. `struct nvec_chip` is exposed broadly, so child code can depend on implementation details rather than a narrow API.

## Test/Build Signals
All NVEC child modules should compile against this header and resolve the exported `nvec_write_*`, notifier, and message-free symbols.
