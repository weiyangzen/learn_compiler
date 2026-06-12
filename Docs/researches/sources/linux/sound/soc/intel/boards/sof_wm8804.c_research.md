# Research: sources/linux/sound/soc/intel/boards/sof_wm8804.c

## Purpose
This SOF machine driver supports WM8804/Hifiberry Digi+ style SPDIF output on UP and UP2 boards. It configures codec PLL/status bits and optional board GPIOs used to select 44.1 kHz or 48 kHz clock families.

## Important APIs and Data Structures
`struct sof_card_private` stores two clock-select GPIOs and the last configured sample rate. `sof_wm8804_hw_params()` computes MCLK frequency/divider/status bits, toggles GPIOs, sets codec PLL/sysclk, and updates the SPDIF sampling-frequency bits. DMI quirks identify UP2 boards requiring GPIO lookup-table setup.

## Control Flow
Probe allocates context, checks DMI quirks, installs GPIO lookup table and obtains GPIOs for UP2, fixes the codec I2C name from ACPI HID, stores context, and registers the card. Remove unregisters the GPIO lookup table for UP2. Runtime hw_params reconfigures only when the sample rate changes.

## Dependencies
It depends on ASoC, WM8804 codec definitions, ACPI, DMI, GPIO descriptor/machine APIs, and platform data from `snd_soc_acpi_mach`.

## Integration Points
The static DAI link connects `SSP5 Pin` to `wm8804-spdif`; probe rewrites the codec name based on the matched ACPI device. GPIO lookup maps UP2 board pins via ACPI device `INT3452:01`.

## Risks
Only a fixed set of sample rates is supported; others fail with `-EINVAL`. GPIO lookup uses board-specific ACPI names and can fail probe on UP2. The fixed 27 MHz sysclk assumption is board-specific. Static codec DAI link mutation is not multi-instance safe.

## Test and Build Signals
Build requires WM8804 codec support. Runtime validation includes successful ACPI codec lookup, GPIO acquisition on UP2, playback at supported sample rates from 32 kHz to 192 kHz, correct GPIO clock-family toggling, and clean lookup-table removal.
