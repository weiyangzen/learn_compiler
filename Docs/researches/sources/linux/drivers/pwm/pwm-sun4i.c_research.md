# Research: sources/linux/drivers/pwm/pwm-sun4i.c

## Purpose
This driver supports Allwinner sun4i-style PWM controllers across several SoC variants. It handles one or two PWM channels, optional prescaler bypass, optional direct module-clock output, and variant-specific clocks/resets.

## Important APIs and Data Structures
`struct sun4i_pwm_data` records variant capabilities: prescaler bypass, direct mod-clock output, and channel count. `struct sun4i_pwm_chip` stores bus clock, module clock, optional reset, MMIO base, and match data. `prescaler_table` maps hardware prescaler selector values to divisors.

## Control Flow
Probe gets match data, maps registers, obtains module and optional bus clocks, gets optional reset, deasserts reset, enables the bus clock, registers the chip, and unwinds on failure. `get_state()` decodes bypass, prescaler, polarity, enable, duty, and period from control and period registers. Apply enables the module clock if the current state is disabled, calculates duty/period/prescaler or bypass, updates control and period registers, enables or disables output, waits one full previous period before turning off clock gating for disabled state, and disables the module clock.

## Dependencies
The driver depends on OF match data, platform MMIO, common clocks, reset controls, sleep/delay helpers, and PWM core support.

## Integration Points
Supported compatibles include `allwinner,sun4i-a10-pwm`, `sun5i-a10s`, `sun5i-a13`, `sun7i-a20`, `sun8i-h3`, `sun50i-a64`, and `sun50i-h6`. The bus clock remains enabled for simple register access.

## Risks
Direct clock bypass ignores normal PWM parameters and may not complete the current period. Prescaler changes require clock gating and can affect output timing. Very long previous periods can make disable sleep. The source comment contains an output-completion limitation for bypass mode.

## Test and Build Signals
Validation should cover each variant capability combination, bypass state reporting, prescaler bypass value 15, disable wait behavior, and reset/bus-clock cleanup on probe failure and remove.
