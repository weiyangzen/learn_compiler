# Research: sources/linux/drivers/pwm/pwm-brcmstb.c

## Purpose
This driver supports the Broadcom BCM7038/STB PWM block with two channels, using a variable-frequency generator feeding a constant-frequency PWM generator.

## Important APIs/Data Structures
- `struct brcmstb_pwm` stores MMIO base and clock.
- Endian-aware `brcmstb_pwm_readl()` and `brcmstb_pwm_writel()` handle big-endian MIPS configurations.
- `brcmstb_pwm_config()` computes control word, period, and on-time values.
- `brcmstb_pwm_enable_set()` controls output enable, start, and open-drain bits.

## Control Flow
Probe enables the clock, maps MMIO, registers a two-channel chip, and stores driver data. Apply rejects inverted polarity, disables if requested, otherwise computes a suitable `cword` by halving until period/on values fit 8-bit fields, programs cword and constant-frequency output, writes period/on registers, and enables a previously disabled channel.

## Dependencies
The driver depends on OF matching, MMIO accessors, clock framework support, PM sleep callbacks, and the PWM core.

## Integration Points
It binds to `brcm,bcm7038-pwm` and platform alias `pwm-brcmstb`. PM callbacks disable and re-enable the clock for the platform device.

## Risks
Only normal polarity is accepted. Period and on values are constrained to 8-bit fields and cword powers of two, so unsupported periods return `-EINVAL`. Full-duty handling uses a special period/on programming sequence. Endianness handling is conditional and must match SoC bus behavior.

## Test/Build Signals
Build requires `CONFIG_PWM_BRCMSTB`. Runtime tests should cover normal duty, full-duty special case, too-long periods, enable/disable bits, big-endian register access where applicable, and suspend/resume clock handling.
