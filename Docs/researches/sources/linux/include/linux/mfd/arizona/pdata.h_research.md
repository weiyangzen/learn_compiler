# Research: sources/linux/include/linux/mfd/arizona/pdata.h

## Purpose
This header defines platform data for Wolfson/Cirrus Arizona audio MFD devices. It describes GPIO defaults, regulator child configuration, clocking, jack/headphone/microphone detection, digital microphone references, input/output modes, speaker/haptic options, and general-purpose switch control.

## Important APIs and Data Structures
GPIO field masks, shifts, and widths describe the packed GPIO default register format: direction, pull-up/down, level, polarity, output configuration, debounce, and function selection. Size constants define array bounds for GPIOs, inputs, microphone biases, outputs, audio interfaces, and PDM speakers.

`struct arizona_micbias` describes MICBIAS voltage and behavior flags such as external capacitor, discharge, soft-start, and bypass. `struct arizona_micd_config` describes a microphone-detection source/bias pairing and whether GPIO is involved. `struct arizona_micd_range` maps impedance thresholds to input-layer key codes.

`struct arizona_pdata` is the top-level platform data. It includes reset GPIO descriptor, MICVDD and LDO1 regulator platform data, 32 kHz clock source, IRQ flags, GPIO base/defaults, AIF max-channel clocking, jack-detect and headphone-detect settings, microphone-detect timing/range/config arrays, DMIC references, MICBIAS settings, input modes, output mono flags, output volume limits, PDM speaker settings, haptic actuator type, optional legacy IRQ GPIO, and GPSW configuration.

## Control Flow
The Arizona core consumes this structure during probe to configure reset, regulators, IRQ polarity, GPIO pin defaults, clock assumptions, and child-driver defaults. Codec and accessory-detection code later use the same data to select jack-detect behavior, mic-detect debounce/rates/timeouts, impedance-to-key mappings, input modes, and output constraints.

## Dependencies
The header depends on device-tree binding constants for Arizona, Arizona LDO1 and microphone-supply regulator platform data, GPIO descriptors, and regulator init data. It also conditionally exposes a legacy integer IRQ GPIO when `CONFIG_GPIOLIB_LEGACY` is enabled.

## Integration Points
Integration points include the Arizona MFD core, regulator children, GPIO/pinctrl-like setup, ASoC codec configuration, jack detection, input key reporting for headset buttons, clock framework, external reset GPIO handling, PDM speaker configuration, and haptic output behavior.

## Risks
Many arrays are fixed-size and index semantics are device-family-specific, especially `inmode` where WM8998 maps indexes differently from WM5102/WM5110/WM8280/WM8997. GPIO default values are packed bitfields, so malformed constants can change multiple pin properties. Mic-detect ranges and configurations are pointer/length pairs with no local validation. Platform data must align with board wiring for jack polarity, GPIO5 use, MICBIAS, DMIC references, and output topology.

## Test and Build Signals
Build signals include Arizona MFD and codec drivers compiling with platform-data and device-tree binding headers. Runtime signals include reset GPIO operation, regulator child setup for MICVDD/LDO1, GPIO defaults programmed as intended, jack/mic/headphone detection matching hardware insertion tests, headset button key reporting through configured impedance ranges, and output volume limits applied by codec controls.
