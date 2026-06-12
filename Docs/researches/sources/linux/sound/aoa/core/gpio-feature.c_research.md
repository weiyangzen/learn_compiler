# Research: sources/linux/sound/aoa/core/gpio-feature.c

## Purpose
Implements an AOA GPIO backend using PowerMac feature calls and interrupt-driven jack detection.

## Important APIs/Data Structures
Exports `ftr_gpio_methods`, a `struct gpio_methods` instance implementing init/exit, mute setters/getters, reset, notification registration, and detect queries.

## Control Flow
Initialization discovers GPIO device-tree nodes and IRQs, configures dual-edge detection, and prepares notification work. Setters call feature GPIO helpers with active-state inversion. IRQ handlers schedule work that invokes registered callbacks in process context. Exit frees IRQs and releases nodes.

## Dependencies
Depends on PowerMac feature APIs, Open Firmware device nodes, IRQ handling, delayed work, mutexes, and AOA GPIO contracts.

## Integration Points
The layout fabric chooses this backend for platforms using feature GPIOs and passes the resulting `gpio_runtime` to codecs for mute/reset/detect behavior.

## Risks
Device-tree naming and active-state interpretation are platform-specific. Notification registration must avoid double assignment and safely tear down IRQ/work state. Dual-edge GPIO setup is hardware-sensitive.

## Test/Build Signals
Runtime signals include detected GPIO nodes/IRQs, headphone/line-in/line-out notification callbacks, correct mute polarity, and clean free on exit.
