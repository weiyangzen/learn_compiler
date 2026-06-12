# Research: sources/linux/drivers/leds/leds-cobalt-qube.c

## Purpose
This platform driver controls the front LED pair on Cobalt Qube systems through a memory-mapped LED port. It exposes the pair as one logical LED.

## Important APIs/Data Structures
The file uses global `led_port` and `led_value` state, with bit masks `LED_FRONT_LEFT` and `LED_FRONT_RIGHT`. A static `led_classdev` named `qube::front` sets default brightness to `LED_FULL` and uses `qube_front_led_set()`.

## Control Flow
Probe obtains the memory resource, maps it with `devm_ioremap()`, initializes the cached LED value to both front bits, and registers the class device with devres. Brightness set updates the cached value to either both front bits on or zero, then writes the byte to the mapped port.

## Dependencies
It depends on platform resources, MMIO mapping from `linux/io.h`, LED class, and Cobalt platform device creation.

## Integration Points
The platform alias is `cobalt-qube-leds`. User space sees one LED device and controls both physical front indicators together.

## Risks
The driver uses global state and supports only one device instance. There is no explicit lock around `led_value`, which is acceptable only if the LED core serialization and single instance assumptions hold. Resource size and port semantics are platform-specific.

## Test/Build Signals
Build with platform/MMIO/LED class support. Runtime validation is successful MMIO mapping, `qube::front` registration, correct initial on state, brightness zero turning both bits off, nonzero turning both bits on, and devres cleanup on unbind.
