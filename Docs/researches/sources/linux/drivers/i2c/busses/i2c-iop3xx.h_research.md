# Research: sources/linux/drivers/i2c/busses/i2c-iop3xx.h

## Purpose

This private header defines the register offsets, bit masks, error codes, and adapter-private state used by `i2c-iop3xx.c`. It is scoped to Intel XScale IOP3xx and IXP4xx-style I2C controller hardware and is not a public subsystem API.

## Important APIs/Data Structures

The key data structure is `struct i2c_algo_iop3xx_data`, which carries the memory-mapped register base, wait queue, spinlock, enabled/received status masks, adapter id, and optional raw GPIO descriptors used to clear platform GPIO output bits before enabling the controller.

The register constants describe the controller's compact register block: control (`CR_OFFSET`), status (`SR_OFFSET`), slave address, data buffer, clock control, and bus monitor. The control bits cover unit reset, unit enable, SCL enable, start/stop, byte transfer, NACK, and interrupt enables. Status bits cover bus error, arbitration loss, receive full, transmit empty, bus busy, unit busy, and NACK.

The header also defines internal negative error encodings based on `I2C_ERR`, with `I2C_ERR_BERR` and `I2C_ERR_ALD` used by the C file to translate controller status into transfer failures.

## Control Flow

There is no executable control flow in this file. The constants are consumed by the implementation to reset the controller, enable interrupts, wait for status transitions, and issue byte-level master transfers.

## Dependencies

The structure uses kernel types from headers included by the C file: `void __iomem`, `wait_queue_head_t`, `spinlock_t`, `u32`, and `struct gpio_desc`. It depends on the implementation including the appropriate Linux kernel headers before including this private header.

## Integration Points

The header integrates with `i2c-iop3xx.c` only. Its register layout drives all MMIO access in the implementation, and `struct i2c_algo_iop3xx_data` is stored as `i2c_adapter.algo_data`.

## Risks

The register definitions assume the IOP3xx/IXP4xx hardware layout and raw status semantics. Incorrect reuse with another controller would cause invalid MMIO. The `MYSAR` constant is fixed at zero and the C file relies on it to avoid self-addressing a local target address that can hang some hardware. Since status and control interrupt bits do not align, the implementation must translate carefully rather than reusing masks blindly.

## Test/Build Signals

This file is compiled indirectly with `i2c-iop3xx.c`. Useful build signals are successful compilation of the driver and absence of missing type errors from the private struct. Runtime signals come from the C file: successful platform probe, IRQ registration, adapter registration, and I2C transfers without timeout, bus error, or arbitration-loss returns.
