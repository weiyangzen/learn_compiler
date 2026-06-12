# Research: sources/linux/drivers/leds/leds-bcm6328.c

## Purpose
This platform driver supports Broadcom BCM6328 LED controllers. It registers firmware-described LEDs backed by memory-mapped serial/parallel LED controller registers.

## Important APIs/Data Structures
The driver uses a per-controller private structure with MMIO base, lock, active-low/serial settings, and per-LED state. Per-LED classdevs store the bit number and cached hardware mode. Register and bit macros define LED mode, hardware control, serial shift, polarity, and blink behavior.

## Control Flow
Probe maps the controller resource, reads controller-level DT properties, initializes hardware mode registers, then iterates child nodes. Each child supplies a `reg` LED index and default state; the driver initializes brightness, writes initial state, assigns `brightness_set`, and registers the LED with `devm_led_classdev_register_ext()`. Brightness updates compute whether a bit should be set or cleared under active-low semantics and update the controller register under a spinlock.

## Dependencies
It depends on platform devices, OF child parsing, MMIO accessors, spinlocks, LED class, and Broadcom-specific register layout.

## Integration Points
Device tree compatible data binds the controller and child nodes define individual LEDs. User-space LED brightness and triggers reach the controller through the LED core callback.

## Risks
The register model mixes hardware-controlled and software-controlled LEDs; incorrect mode programming can fight external hardware functions. Active-low and serial modes affect bit semantics. Spinlock-protected read/modify/write must cover all shared register updates.

## Test/Build Signals
Build requires OF, platform, MMIO, and LED class support. Runtime signals are successful resource mapping, child `reg` validation, default-state handling, active-low correctness, no lost updates with multiple LEDs, and expected serial/parallel controller setup.
