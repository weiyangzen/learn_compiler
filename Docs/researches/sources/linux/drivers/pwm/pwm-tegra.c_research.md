# Research: sources/linux/drivers/pwm/pwm-tegra.c

## Purpose
This driver supports NVIDIA Tegra PWM controllers. Older SoCs expose a multi-channel controller sharing one clock rate, while newer SoCs expose one channel per controller and can adjust the source clock dynamically through OPP rate requests.

## Important APIs and Data Structures
`struct tegra_pwm_soc` defines channel count and maximum IP frequency per SoC. `struct tegra_pwm_chip` stores the clock, reset, cached clock rate, minimum period, MMIO base, and SoC data. The register format combines enable, 8-bit duty division, and 13-bit frequency scale.

## Control Flow
Probe gets match data, maps MMIO, initializes Tegra OPP support, enables runtime PM, sets the maximum clock frequency, caches the actual rate, computes minimum period, deasserts reset, registers the chip, and idles runtime PM. Apply rejects non-normal polarity, disables via runtime PM when requested, otherwise computes duty ticks, optionally changes source clock on single-channel hardware, computes scale, resumes runtime PM for disabled channels before writing, and enables if needed.

## Dependencies
The driver depends on Tegra common OPP initialization, PM OPP rate setting, runtime PM, reset controls, pinctrl PM, clocks, platform MMIO, and the PWM core.

## Integration Points
OF compatibles are `nvidia,tegra20-pwm`, `nvidia,tegra186-pwm`, and `nvidia,tegra194-pwm`. Runtime PM callbacks prepare/disable the clock and switch pinctrl states. System sleep uses runtime PM force suspend/resume.

## Risks
The hardware stops abruptly on disable and does not complete the current period when reconfigured. Duty values outside limits return `-EINVAL`; periods below the SoC-derived minimum are rejected. Multi-channel variants cannot tune clock rate independently per channel.

## Test and Build Signals
Validation should cover Tegra20 multi-channel shared-rate behavior, Tegra186/194 dynamic OPP rate changes, reset assertion on remove, runtime PM clock/pinctrl transitions, and rejection of too-small periods.
