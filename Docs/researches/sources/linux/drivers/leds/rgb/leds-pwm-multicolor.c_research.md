# Research: sources/linux/drivers/leds/rgb/leds-pwm-multicolor.c

## Purpose
This platform driver implements a multicolor LED from several PWM-controlled channels under a `multi-led` firmware node.

## Important APIs/Data Structures
`struct pwm_led` stores each PWM device, cached state, and active-low flag. `struct pwm_mc_led` stores the multicolor class device, mutex, and flexible array of PWM channels. The driver uses `devm_fwnode_pwm_get()`, `pwm_init_state()`, `pwm_apply_might_sleep()`, and `devm_led_classdev_multicolor_register_ext()`.

## Control Flow
Probe obtains the `multi-led` child node, counts its child channel nodes, allocates private state and subled descriptors, reads `max-brightness`, parses each subnode for PWM, active-low flag, and color, registers the multicolor LED, then applies initial brightness. Runtime brightness set calculates per-color brightness with `led_mc_calc_color_components()`, scales each channel brightness to PWM duty cycle, optionally inverts for active-low channels, keeps PWM enabled unless suspended, and applies each PWM state under a mutex.

## Dependencies
The driver depends on platform devices, firmware node properties, PWM framework, LED multicolor class, LED class suspend flags, and mutexes. It matches `pwm-leds-multicolor`.

## Integration Points
The firmware hierarchy has a controller node with a named `multi-led` child and PWM channel children. LED core exposes a single multicolor LED while PWM framework owns the physical outputs.

## Risks
Probe does not reject zero channel count before allocation/registration. If applying one PWM fails, previously updated channels remain changed, so partial color updates are possible. Keeping PWMs enabled mirrors the single-color PWM LED tradeoff and can interact with suspend/inactive-level behavior. The `multi-led` fwnode is manually put on error paths but not after successful probe.

## Test/Build Signals
Build with PWM and LED multicolor support. Runtime tests should cover missing `multi-led`, invalid/missing channel color, active-low duty inversion, max-brightness scaling, suspend flag behavior, and multi-channel partial failure handling.
