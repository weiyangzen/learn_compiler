# Research: sources/linux/drivers/pwm/pwm-pca9685.c

## Purpose
I2C driver for the NXP PCA9685 16-channel 12-bit PWM LED controller. It exposes 16 individual PWM channels plus an extra all-LED channel using waveform callbacks and runtime PM.

## Important APIs/Data Structures
- `struct pca9685` stores regmap, mutex, and bitmap of enabled/requested PWM channels.
- `struct pca9685_waveform` stores four ON/OFF bytes plus prescale.
- PWM ops include waveform round/read/write plus `.request` and `.free`.
- Regmap config defines readable/writeable/volatile registers for PCA9685.

## Control Flow
Probe allocates 17 channels, initializes I2C regmap, configures MODE2 output polarity/open-drain options, disables subaddresses/allcall and enables auto-increment, resets all LED registers, registers the PWM chip, and enables runtime PM/sleep mode. Request marks individual channels enabled in the bitmap and resumes the chip. Round-to-hardware picks a prescale unless another active channel locks it, computes ON/OFF counters including full-on/full-off encodings, and returns `1` when rounding was needed. Write changes chip-wide prescale only when allowed, entering sleep during prescale update, then bulk-writes four channel registers. Free clears bitmap and runtime PM reference.

## Dependencies
Depends on I2C, regmap, runtime PM, mutex/bitmap helpers, OF/ACPI/I2C IDs, and PWM waveform core.

## Integration Points
Properties `invert` and `open-drain` alter MODE2 behavior. The all-LED pseudo-channel uses global ALL_LED registers and affects all physical channels.

## Risks
One prescaler is shared for the chip; active channels can prevent period changes with `-EBUSY` or force use of the current prescale. Runtime PM sleep/wake is required for oscillator power. The all-LED channel has global side effects. MODE2 inversion is chip-wide and outside per-PWM polarity semantics.

## Test/Build Signals
Build with I2C, regmap, PM runtime, and PWM waveform support. Runtime tests should cover prescale locking, all-LED channel behavior, full-on/full-off encodings, runtime suspend/resume, `invert`/`open-drain` properties, and period rounding return codes.
