# Research: sources/linux/drivers/i2c/busses/i2c-synquacer.c

## Purpose
This file implements the Socionext/Fujitsu SynQuacer I2C controller as a numbered Linux I2C adapter. It supports standard and fast mode master transfers using a small interrupt-driven state machine over byte-wide controller registers, with both OF and ACPI binding support.

## Important APIs and Data Structures
`struct synquacer_i2c` stores the completion, active message pointer, message count/index/byte pointer, IRQ, device, MMIO base, peripheral clock rate, selected speed in kHz, timeout, current state, and adapter. `enum i2c_state` tracks idle, start, read, and write phases.

The adapter algorithm is `synquacer_i2c_algo`, with `.xfer = synquacer_i2c_xfer` and I2C/SMBus-emulated functionality. Register macros describe bus status/control, clock, address, data, and secondary bus-control registers. `synquacer_i2c_ops` is a template adapter with retries set to 5.

## Control Flow
Probe reads bus speed from ACPI or `clock-frequency`, reads or derives `pclkrate` from property/optional `pclk`, validates the PCLK range, maps registers, requests IRQ, initializes adapter metadata and completion, selects standard or fast mode, initializes hardware clocks/registers, and registers a numbered adapter.

`synquacer_i2c_xfer` calculates a transfer timeout from message lengths, retries `synquacer_i2c_doxfer` up to adapter retries on `-EAGAIN`, and resets hardware between retries. `doxfer` initializes hardware, refuses a busy bus, primes message state, starts the first address phase, and waits for completion. The ISR handles bus errors/arbitration loss, ACK failures, writes bytes from the current message, reads data bytes while ignoring the first-byte/address echo, emits ACK/NACK control for reads, performs repeated starts between messages, and stops/completes after the final message.

## Dependencies
The driver depends on Linux I2C, platform device support, ACPI/OF, optional clock framework, IRQs, completions, MMIO byte accessors, and timing helpers. It matches OF `socionext,synquacer-i2c` and ACPI ID `SCX0003`.

## Integration Points
The adapter registers via `i2c_add_numbered_adapter`, propagates ACPI companion data, supports `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`, and uses device properties for `clock-frequency` and `socionext,pclk-rate`. It integrates retry behavior with the I2C core through `adap->retries`.

## Risks
The transfer state machine uses shared mutable message pointers from IRQ context and relies on completion for serialization. Timeout calculation is approximate and based on byte counts, not every bus-level condition. `synquacer_i2c_stop` overloads `msg_idx` with negative error codes, which works but can be confusing. Clock-rate formulas are macro-heavy and sensitive to PCLK boundaries around 18 MHz. Only standard and fast mode are selected.

## Test and Build Signals
Build signals include ACPI/OF/platform and I2C support. Runtime tests should cover OF and ACPI probe, PCLK property and clock-derived PCLK, standard/fast transfers, multi-message repeated starts, zero-length last messages, ACK failure, arbitration loss retries, timeout reset behavior, and adapter numbering from platform ID.
