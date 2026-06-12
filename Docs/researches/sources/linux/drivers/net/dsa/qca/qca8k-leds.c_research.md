# Research: sources/linux/drivers/net/dsa/qca/qca8k-leds.c

## Purpose
This file implements LED class support and hardware netdev-trigger offload for QCA8K switch port LEDs. It maps per-port/per-LED logical LED devices to QCA8K LED control registers and registers child firmware-node LEDs with the kernel LED subsystem.

## Important APIs/Data Structures
- `struct qca8k_led` stores logical LED number, port number, previous hardware rule, private driver state, and `led_classdev`.
- `struct qca8k_led_pattern_en` carries the selected register and shift for a given port/LED enable field.
- `qca8k_setup_led_ctrl()` is the exported setup entry point called by QCA8K switch setup.
- LED class callbacks implement brightness, blink, hardware-control support, hardware-control set/get, trigger validation, and netdev association.

## Control Flow
Setup iterates switch ports and firmware LED child nodes, maps PHY indexes to switch ports, initializes a `led_classdev`, and registers each LED. Brightness and blink callbacks compute the special register/shift layout for ports 0 through 4 and update pattern enable bits. Hardware control callbacks translate netdev trigger rules into QCA8K LED rule bits, preserve/restore previous rules when offload is toggled, and expose supported trigger capabilities.

## Dependencies
- QCA8K register definitions and state from `qca8k.h`.
- LED class, LED triggers, firmware property, regmap, and DSA APIs.
- The config guard in `qca8k_leds.h` and `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT`.

## Integration Points
- Called from `qca8k_setup()` in `qca8k-8xxx.c` when LED support is enabled.
- Firmware child nodes under switch ports describe individual LEDs.
- The LED subsystem exposes registered LEDs to userspace and can offload netdev trigger behavior into switch hardware.
- DSA port lookup is used to bind hardware-controlled LEDs to the correct user netdevice.

## Risks
- QCA8K LED registers are not linearly mapped: ports 1-3 share fields in `QCA8K_LED_CTRL3_REG`, while ports 0 and 4 use per-LED registers with different shifts.
- Hardware blink supports only 4 Hz; other blink requests intentionally fall back to software.
- Trigger offload only supports a subset of netdev trigger rules, so unsupported rules must return `-EOPNOTSUPP`.
- Incorrect firmware LED indexing can register LEDs against the wrong port or LED lane.

## Test/Build Signals
- Build signal: included only when `CONFIG_NET_DSA_QCA8K_LEDS_SUPPORT` is enabled.
- Probe signal: firmware LED nodes should create LED class devices without register errors.
- Runtime signal: brightness, 4 Hz blink, and netdev trigger offload should update QCA8K LED control registers.
- Negative signal: unsupported trigger rules or non-4 Hz blink requests should return errors that allow software fallback.
