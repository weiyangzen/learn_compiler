# Research: sources/linux/drivers/i2c/busses/i2c-mv64xxx.c

## Purpose
This file implements the Marvell mv64xxx host bridge I2C controller driver, also used by compatible Allwinner controllers. It provides an interrupt-driven I2C finite state machine, optional short-transfer transaction offload, atomic polling transfers, runtime PM, clock/reset handling, and optional pinctrl-based bus recovery.

## Important APIs/Data Structures
- `struct mv64xxx_i2c_data` stores active messages, state/action, abort flag, control bits, register base and offsets, address bytes, byte counters, clock factors, clocks, wait queue, spinlock, adapter, offload/errata flags, reset control, recovery info, and atomic-mode flag.
- `struct mv64xxx_i2c_regs` abstracts different register layouts for Marvell and Allwinner-style controllers.
- State/status/action macros define controller FSM states, I2C status values, bridge offload registers, and control bits.
- `mv64xxx_i2c_algo` implements normal `.xfer`, `.xfer_atomic`, and `.functionality`.

## Control Flow
Probe accepts either platform data or OF configuration, maps registers, acquires optional clocks, gets the IRQ, configures clock divider factors and register offsets, optionally enables transaction offload and errata delay from compatible strings, initializes recovery info if pinctrl is available, enables runtime PM, requests the IRQ, and registers a numbered adapter.

Normal transfers resume the device through runtime PM, install the message array, then either use offload for supported short transactions or run the byte-level FSM. The FSM starts with `START`, reacts to controller status codes by selecting actions such as send address, send data, receive data, restart, or stop, and wakes the waiter when the transaction completes or aborts. The IRQ handler optionally handles bridge-offload interrupts first, then loops while the controller interrupt flag is set, reading status, advancing the FSM, and clearing the flag when required by the controller variant.

The offload path supports one read, one write, or a write-read pair where each message length is one to eight bytes. It writes bridge control and optional TX registers, waits for completion, reads RX registers for read cases, and clears bridge cause/control. Atomic transfers disable interrupt-driven waiting and poll the ISR logic with short delays.

## Dependencies
- Linux platform, OF, I2C, interrupt, waitqueue, spinlock, clock, reset, runtime PM, pinctrl recovery, and MMIO APIs.
- OF compatibles `allwinner,sun4i-a10-i2c`, `allwinner,sun6i-a31-i2c`, `marvell,mv64xxx-i2c`, `marvell,mv78230-i2c`, and `marvell,mv78230-a0-i2c`.
- Optional legacy platform data `struct mv64xxx_i2c_pdata`.

## Integration Points
- Registers an I2C adapter with normal and atomic transfer hooks and `I2C_FUNC_10BIT_ADDR`.
- Runtime PM suspends by asserting reset and disabling clocks; resume enables clocks, resets hardware, and reinitializes registers.
- Bus recovery is attached when pinctrl recovery data is available.
- OF clock-frequency drives baud factor search; compatible strings select register layout and hardware quirks.

## Risks
- The FSM and offload paths share state fields; offload eligibility must remain strict to avoid unsupported bridge transactions.
- Timeout handling sets abort state, waits again, then resets hardware and calls bus recovery if still blocked.
- `memcpy()` into two-word offload buffers assumes message length was checked to one to eight bytes.
- Allwinner `irq_clear_inverted` behavior changes interrupt clearing semantics and must match hardware.
- Runtime PM wraps transfers, so suspend/resume bugs can appear as transfer timeouts or lost register programming.

## Test/Build Signals
- Builds as GPL platform driver `mv64xxx_i2c`.
- Probe diagnostics include OF clock/config errors, pinctrl recovery unavailability, IRQ registration failure, and adapter registration failure.
- Runtime errors include controller FSM error logs, I2C bus locked messages, bridge status errors, NACK `-ENXIO`, timeout `-ETIMEDOUT`, and recovery attempts.
- Tests should cover normal byte FSM transfers, atomic transfers, offloaded 1-8 byte reads/writes/write-read pairs, 10-bit addressing, runtime PM autosuspend, bus recovery, and compatible-specific register layouts.
