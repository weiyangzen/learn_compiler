# Research: sources/linux/drivers/pwm/pwm-imx-tpm.c

## Purpose
i.MX7ULP TPM PWM driver. It exposes TPM channels discovered from the PARAM register and manages a shared counter/period across all channels.

## Important APIs/Data Structures
- `struct imx_tpm_pwm_chip` contains clock, MMIO base, mutex, requested-user count, enabled-channel count, and cached real period.
- `struct imx_tpm_pwm_param` stores computed prescale, MOD, and CnV values.
- Core helpers are `pwm_imx_tpm_round_state()`, `pwm_imx_tpm_apply_hw()`, and `pwm_imx_tpm_get_state()`.
- PWM ops include `.request`, `.free`, `.get_state`, and `.apply`.

## Control Flow
Probe maps MMIO, enables the clock, reads channel count, allocates the chip, initializes the mutex, counts already-enabled channels, and adds the chip. Request/free increment and decrement `user_count`. Apply rounds requested state to hardware-supported values, locks, updates shared prescale/MOD only when permitted, writes duty CnV, waits for MOD/CnV latch, applies polarity/output mode, and starts or stops the shared counter based on `enable_count`. Suspend refuses if any channel is enabled, resets cached period, disables the clock, and selects sleep pinctrl; resume restores default pinctrl and clock.

## Dependencies
Depends on platform MMIO, common clock, pinctrl PM helpers, OF compatible `fsl,imx7ulp-pwm`, and mutex serialization.

## Integration Points
Consumers interact through PWM core. System PM integrates with pinctrl states and requires consumers to disable PWM before suspend.

## Risks
The TPM counter and period are shared, so different periods across users return `-EBUSY`. Polarity changes while a channel is active return `-EBUSY`. Period/duty updates are not fully atomic, and latch polling can return `-ETIME`. Suspend fails if any channel remains enabled, which can block system sleep.

## Test/Build Signals
Build with i.MX platform PWM support, clk, pinctrl, and PM. Runtime tests should cover multi-channel shared-period conflicts, polarity while active, latch timeout handling, get_state after resume, and suspend rejection when enabled.
