# Research: sources/linux/drivers/input/input-core-private.h

## Purpose

`input-core-private.h` declares input-core-internal helpers that should not be used by ordinary input drivers or handlers. It provides a small private bridge between `input.c` and `input-mt.c`.

## Important APIs/Data Structures

- Forward declaration: `struct input_dev`.
- `input_mt_release_slots(struct input_dev *dev)` releases active multitouch slots during core state reset paths.
- `input_handle_event(struct input_dev *dev, unsigned int type, unsigned int code, int value)` is the core event-disposition function used internally and by multitouch slot cleanup.

## Control Flow

The header itself has no executable flow. It allows `input.c` to call `input_mt_release_slots()` while allowing `input-mt.c` to call `input_handle_event()` for synthetic slot and tracking-id releases under the input event lock.

## Dependencies

The file depends only on include guards and the shared `struct input_dev` type. Implementations live in `input.c` and `input-mt.c`.

## Integration Points

This header is included by `input.c` and `input-mt.c`. It defines the boundary for private coordination between the core event engine and the multitouch library, especially for release/inhibit/unregister flows that must synthesize events without exposing those helpers as public driver APIs.

## Risks

Adding declarations here expands private coupling inside the input subsystem. Using these helpers from external drivers would bypass documented public APIs and locking assumptions. Both declared functions assume `dev->event_lock` state in important call paths, so misuse can race normal event delivery.

## Test/Build Signals

Build signals are compile-time: `input.c` and `input-mt.c` must agree on prototypes. Runtime signals are indirect, including clean release of multitouch contacts on inhibit, reset, suspend, and unregister without stuck slots or lockdep complaints.
