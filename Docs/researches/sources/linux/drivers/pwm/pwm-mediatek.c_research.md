# Research: sources/linux/drivers/pwm/pwm-mediatek.c

## Purpose
General-purpose MediaTek PWM driver for many MT SoCs. It exposes SoC-specific channel counts and register layouts using PWM waveform callbacks and per-channel clocks.

## Important APIs/Data Structures
- `struct pwm_mediatek_of_data` defines channel count, PWM4/5 register fixup, 26 MHz select register, and channel register layout.
- `struct pwm_mediatek_chip` stores MMIO base, top/main clocks, SoC data, and flexible array of per-channel clocks/rates.
- `struct pwm_mediatek_waveform` stores enable, clock divider, period width, and threshold values.
- PWM ops are waveform round/read/write callbacks.

## Control Flow
Probe matches SoC data, allocates chip and per-channel clock array, maps MMIO, gets top/main and `pwmN` clocks, locks per-channel clock rates exclusively, initializes clocks for already-enabled channels, and registers. Round-to-hardware computes period counts and divider from cached clock rate, clamps/rounds where needed, and disables output when duty rounds to zero. Read enables clocks, reads global enable and channel registers, handles MT7623 PWM4/5 fixups, and disables temporary clocks. Write enables clocks, turns on a channel with an extra clock reference if needed, selects bus clock instead of 26 MHz where applicable, writes CON/WIDTH/THRES, or disables and drops the retained clock reference.

## Dependencies
Depends on OF match data, platform MMIO, multiple named clocks, exclusive clock-rate APIs, and PWM waveform core.

## Integration Points
Supports numerous compatibles from MT2712 through MT6991. Consumers interact through PWM waveform/state APIs; clock topology and register layout are selected by compatible data.

## Risks
Clock reference accounting is subtle: enabled PWM channels intentionally keep an extra clock enable. Clock rates above 1 GHz or zero are rejected. PWM4/5 fixup applies only on selected SoCs. Disabled/too-small duty both encode as disabled, so readback reports a minimal period with zero duty. Dynamic clock-rate changes are prevented via exclusive rate locks.

## Test/Build Signals
Build with MediaTek clock drivers and PWM waveform support. Runtime tests should cover all compatible layouts, already-enabled channels at probe, PWM4/5 fixup, 26 MHz select writes, clock reference balance, and rounding return value `1` for adjusted periods.
