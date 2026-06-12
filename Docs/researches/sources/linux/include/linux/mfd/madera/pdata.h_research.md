# Research: sources/linux/include/linux/mfd/madera/pdata.h

## Purpose
This header defines board/platform configuration data for Cirrus Logic Madera codec MFD devices. It collects reset GPIO, internal regulator platform data, IRQ flags, GPIO/pinctrl configuration, general-purpose switch settings, and codec-specific ASoC platform data.

## Important APIs/Data Structures
`MADERA_MAX_MICBIAS`, `MADERA_MAX_CHILD_MICBIAS`, and `MADERA_MAX_GPSW` define fixed platform-data array sizes. `struct madera_pdata` contains the optional reset GPIO descriptor, LDO1 and MICVDD regulator platform data, primary IRQ mode flags, GPIO base, pinctrl map and count, two general-purpose switch mode values, and nested `struct madera_codec_pdata`.

## Control Flow
Board code or firmware translation populates `struct madera_pdata` before the MFD core initializes the device. The core consumes reset and IRQ settings early, passes regulator substructures to regulator children, applies pinctrl/GPIO configuration, stores GPSW mode values for hardware setup, and hands codec-specific data to the ASoC codec child.

## Dependencies
The header depends on Arizona regulator platform-data structures, Linux regulator machine constraints, basic Linux types, GPIO descriptor and pinctrl-map declarations, and the sound subsystem's `sound/madera-pdata.h`.

## Integration Points
Integration points include reset GPIO control, Madera LDO1 and MICVDD regulator children, IRQ controller setup, GPIO/pinctrl registration, hardware switch configuration, and ASoC codec machine integration.

## Risks
The same platform structure bridges board description and multiple children, so stale or partial data can affect unrelated subsystems. `gpio_configs` must match `n_gpio_configs`; incorrect counts can skip or overrun intended pin mappings. `irq_flags` defaults are described in comments rather than encoded in the type, so core code must apply the active-low default when zero is supplied. GPSW values are raw register-mode values and must match the specific codec datasheet.

## Test/Build Signals
Build signals include Madera core, regulator, GPIO/pinctrl, and codec users compiling with this platform structure. Runtime signals include reset sequencing through the optional GPIO, expected IRQ polarity, regulator child constraints being honored, pinctrl maps applying without conflicts, and codec data reaching the ASoC child.
