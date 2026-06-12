# Research: sources/linux/include/linux/leds-pca9532.h

## Purpose
`leds-pca9532.h` defines platform data and per-LED state for the NXP PCA9532 LED controller driver.

## Important APIs/Data Structures
`enum pca9532_state` encodes off, on, PWM0, PWM1, and keep-existing-state values. `struct pca9532_led` stores channel id, I2C client, LED name, default trigger, embedded `struct led_classdev`, deferred work item, LED type, and current state. `struct pca9532_platform_data` supplies 16 LED descriptors, two PWM values, two prescaler values, and a GPIO base.

## Control Flow
The header declares state only. The driver consumes platform data at probe, registers LED class devices, and uses the work item in each `pca9532_led` to apply state/PWM changes outside atomic contexts.

## Dependencies
It includes `linux/leds.h`, `linux/workqueue.h`, and device-tree LED type bindings from `dt-bindings/leds/leds-pca9532.h`. It references I2C client types via surrounding include context.

## Integration Points
The PCA9532 driver integrates I2C register programming with the LED core and optional GPIO-style numbering through `gpio_base`. Default triggers connect channels to LED trigger behavior.

## Risks
The fixed 16-element array must match hardware channel count. `PCA9532_KEEP` uses `0xff`, distinct from two-bit hardware states, so driver paths must not blindly mask it before handling. Workqueue lifetime must be tied to LED unregister/removal.

## Test/Build Signals
Build with PCA9532 driver and platform or DT users. Runtime signals include probe, channel registration, PWM/prescaler programming, default trigger binding, workqueue updates, and removal without pending-work use-after-free.
