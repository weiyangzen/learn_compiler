# Research: sources/linux/drivers/i2c/busses/i2c-mpc.c

## Purpose
This file implements an I2C adapter driver for Freescale/Motorola MPC107/Tsi107-derived I2C controllers and related 52xx, 512x, 83xx, 85xx, and 86xx processors. It provides an interrupt-driven controller state machine, clock-divider setup for several SoC families, bus recovery, erratum handling, and basic suspend/resume register preservation.

## Important APIs/Data Structures
- `struct mpc_i2c` holds MMIO base, wait queue, spinlock, adapter, IRQ, real clock, divider registers, current control bits, action state, message queue, byte position, completion block flag, result code, ACK expectation, and erratum flag.
- `enum mpc_i2c_action` models transfer phases: start, restart, read begin, read byte, write, and stop.
- `struct mpc_i2c_divider` tables and setup callbacks calculate `FDR` and `DFSRR` values for 52xx/512x and 8xxx-style controllers.
- `fsl_i2c_recovery_info` plugs custom recovery into the I2C core.
- `mpc_algo` implements `.xfer` and `.functionality`.

## Control Flow
Probe allocates driver state, maps registers, requests the shared IRQ, optionally enables the peripheral clock, determines requested clocking from `fsl,preserve-clocking` or `clock-frequency`, invokes a compatible-specific setup callback, reads timeout properties with legacy fallbacks, records erratum `fsl,i2c-erratum-a004447`, initializes the adapter and recovery info, and registers a numbered adapter.

Transfers set the active message array and call `mpc_i2c_execute_msg()`. Execution initializes byte counters and action state under the spinlock, clears status, enables the controller and interrupts, performs the first action, then waits on a wait queue. The IRQ handler clears interrupt status, waits briefly for `CSR_MCF`, and runs `mpc_i2c_do_intr()`, which checks unfinished transfers, arbitration loss, and missing ACKs before advancing the action state. The action routine writes addresses/data, performs dummy reads, handles SMBus block receive length, sets TXAK for final read bytes, and completes or restarts across messages.

On timeout, arbitration loss, or EIO, the driver invokes I2C bus recovery. The normal recovery path synthesizes nine clock pulses with repeated START/STOP sequences, while the A004447 path follows the documented erratum workaround sequence using `CCR_RSVD` and status polling.

## Dependencies
- Linux OF, platform, clock, interrupt, I2C, waitqueue, spinlock, delay, iopoll, and property APIs.
- PowerPC/Freescale headers for MPC52xx, MPC85xx, and SoC-specific clock/prescaler discovery.
- OF compatibles including `mpc5200-i2c`, `fsl,mpc5121-i2c`, `fsl,mpc8313-i2c`, `fsl,mpc8543-i2c`, `fsl,mpc8544-i2c`, and legacy `fsl-i2c`.

## Integration Points
- Registers a numbered adapter and attaches OF node information for child I2C devices.
- Exposes bus recovery through `adapter.bus_recovery_info`.
- Uses firmware properties for clock rate, preserve-clocking behavior, transfer timeout, and the A004447 erratum flag.
- Suspend stores `FDR` and `DFSRR`; resume restores them.

## Risks
- The global `mpc_ops` adapter template is modified for timeout before copying into each instance; multiple controllers with different timeout properties may be sensitive to probe order.
- SMBus block reads mutate `msg->len` after the first returned length byte; callers must provide enough buffer space according to I2C core rules.
- Error recovery manipulates the bus directly and depends on precise delays and interrupt masking to generate the expected pulses.
- The state machine assumes one active transfer per adapter and warns if `i2c->msgs` is non-null.
- Clock setup code is heavily dependent on SoC-specific compile-time configuration and firmware properties.

## Test/Build Signals
- Builds as GPL platform driver `mpc-i2c`.
- Probe logs the selected timeout and reports interrupt attachment or clock enable failures.
- Runtime signals include debug traces for actions, NACK, arbitration loss, unfinished transfer, timeout, block-read protocol errors, and recovery failures.
- Useful tests include 7-bit and 10-bit addressing where supported, multi-message repeated starts, SMBus block reads, timeout recovery, erratum-enabled recovery, suspend/resume divider preservation, and preserve-clocking firmware configurations.
