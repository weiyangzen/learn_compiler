# Research: sources/linux/arch/m68k/include/asm/atari_joystick.h

## Purpose
This header defines the public interface for the Atari joystick driver and the small state structure used to coordinate event delivery.

## Important APIs/Data Structures
The exported functions are `atari_joystick_interrupt` and `atari_joystick_init`, with `atari_mouse_buttons` exposed as shared state. `struct joystick_status` holds `fire`, `dir`, readiness/activity flags, and a `wait_queue_head_t` for blocking consumers until state is updated.

## Control Flow
The intended flow is interrupt-driven: hardware input triggers `atari_joystick_interrupt`, the driver updates `struct joystick_status`, and waiters sleeping on the wait queue wake when data becomes ready. Initialization is centralized in `atari_joystick_init`.

## Dependencies
The file depends on kernel wait-queue support via `wait_queue_head_t`, even though it does not include the defining header itself.

## Integration Points
It connects Atari input hardware handling with higher-level input or legacy joystick consumers. The exported `atari_mouse_buttons` symbol also suggests coordination with Atari mouse handling.

## Risks
The header is small but relies on external definitions and consistent interrupt-to-waitqueue synchronization in the implementation. If callers treat `struct joystick_status` as stable ABI, future layout changes would be risky.

## Test/Build Signals
Build signals are successful inclusion in the Atari joystick driver. Runtime signals are correct interrupt delivery, wakeups, and visible joystick or button state changes.
