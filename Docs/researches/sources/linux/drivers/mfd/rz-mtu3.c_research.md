# Research: sources/linux/drivers/mfd/rz-mtu3.c

## Purpose
This file is the core MFD driver for the Renesas RZ/G2L MTU3a multi-function timer unit. It owns MMIO, reset, clock, shared channel state, and exported register access helpers used by counter and PWM child drivers.

## Important APIs/Data Structures
`struct rz_mtu3_priv` stores MMIO base, reset control, and a spinlock for shared registers. The file exports channel and shared-register helpers such as `rz_mtu3_8bit_ch_read()`, `rz_mtu3_16bit_ch_write()`, `rz_mtu3_shared_reg_update_bit()`, `rz_mtu3_enable()`, `rz_mtu3_disable()`, and `rz_mtu3_is_enabled()`. Register offset lookup tables map logical per-channel register IDs to hardware offsets.

## Control Flow
Probe allocates `struct rz_mtu3` and private data, maps MMIO, gets reset and clock handles, deasserts reset, initializes driver data and per-channel mutexes, registers `rz-mtu3-counter` and `pwm-rz-mtu3` children, and installs a devm cleanup action. Cleanup removes MFD children and asserts reset.

## Dependencies
The driver depends on platform devices, MMIO accessors, reset framework, clocks, spinlocks, MFD core, and public MTU3 definitions from `linux/mfd/rz-mtu3.h`. It also depends on the local `rz-mtu3.h` macros for building register-offset arrays.

## Integration Points
The OF compatible is `renesas,rz-mtu3`. Child drivers call exported symbols to read/write channel registers and to start/stop channels while sharing parent state. The parent stores all `channels[]` metadata and `clk`.

## Risks
Channel start/stop and shared bit updates are protected by a spinlock, but direct channel register helpers do not lock; child drivers must serialize their own channel-specific access. Unsupported 16-bit and 32-bit channel/register combinations silently return zero or do nothing. Offset tables are dense and hardware-specific, so index mismatches can corrupt unrelated registers.

## Test/Build Signals
Build coverage includes the MFD core plus MTU3 counter and PWM children. Runtime signals include successful MMIO/reset/clock acquisition, reset deassertion/assertion pairing, child creation, and correct counter/PWM behavior across all channel groups.
