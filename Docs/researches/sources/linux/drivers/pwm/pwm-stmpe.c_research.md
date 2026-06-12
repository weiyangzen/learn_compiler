# Research: sources/linux/drivers/pwm/pwm-stmpe.c

## Purpose
This driver exposes PWM outputs in STMPE24xx MFD devices, specifically STMPE2401 and STMPE2403. The hardware is programmed through small instruction sequences rather than conventional period/duty registers.

## Important APIs and Data Structures
`struct stmpe_pwm` stores the parent `struct stmpe *` and the last duty byte used to build smooth transition programs. Constants such as `SMAX`, `SMIN`, `LOAD`, `RAMPUP`, `RAMPDOWN`, and `BRANCH` define STMPE PWM instruction words.

## Control Flow
Probe accepts only STMPE2401 and STMPE2403, allocates three PWM channels, enables the parent PWM block, registers the chip, and disables the block on remove. Apply rejects inverted polarity, disables if requested, or calls `stmpe_24xx_pwm_config()` and then enables if needed. Configuration disables an active PWM before rewriting, selects the PWM alternate pin on first use, builds a short instruction program for 0%, 100%, direct load, or ramped transition, writes three 16-bit words byte by byte, reenables if previously active, then sleeps 200 ms for the program to take effect.

## Dependencies
The driver depends on the STMPE MFD API for register access, alternate-function selection, and block enable/disable. It also depends on platform driver probe/remove and the PWM core.

## Integration Points
This is registered with `module_platform_driver_probe()` under the platform name `stmpe-pwm`; it is tied to a parent STMPE device rather than an OF match table in this source. STMPE2401/2403 use pins 21..23 for PWM outputs.

## Risks
The fixed 200 ms sleep makes configuration slow. There is no `.get_state()`, so hardware state is not discoverable. Duty conversion ignores absolute period generation and only maps relative duty into a byte-scale program. Reprogramming is not atomic and depends on parent I/O success.

## Test and Build Signals
Runtime validation should cover both STMPE2401 ramp programming and STMPE2403 load programming, alternate-function setup, disable/reenable reconfiguration, and parent block cleanup. Build requires STMPE MFD support.
