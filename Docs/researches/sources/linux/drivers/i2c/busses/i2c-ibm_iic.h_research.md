# Research: sources/linux/drivers/i2c/busses/i2c-ibm_iic.h

## Purpose

`i2c-ibm_iic.h` is the private hardware definition header for the IBM PPC 4xx IIC driver. It describes the controller register layout, driver-private state, and bit definitions consumed by `i2c-ibm_iic.c`.

## Important APIs and Data Structures

- `struct iic_regs` models the memory-mapped register block, including master data buffer, slave buffer, low/high master and slave address registers, control, mode control, status, extended status, clock divider, interrupt mask, transfer count, extended control/status, and direct control.
- `struct ibm_iic_private` stores the public adapter, mapped register pointer, waitqueue, controller index, IRQ number, fast-mode flag, and clock divider.
- Bit definitions cover `CNTL_*` transfer control, `MDCNTL_*` mode control, `STS_*` status, `EXTSTS_*` extended status, `INTRMSK_*` interrupts, `XFRCNT_*`, `XTCNTLSS_*`, and `DIRCNTL_*` direct bus control.
- `DIRCTNL_FREE(v)` checks whether direct-control input and output bits indicate a free bus.

## Control Flow

The header does not implement runtime control flow. It enables the C file to program hardware by naming register fields and maintaining a private structure that is shared across probe, IRQ handling, transfer, reset, and SMBus quick bit-banging code.

## Dependencies

It includes only `<linux/i2c.h>` for `struct i2c_adapter` and uses Linux annotation types such as `__iomem` through the including C file's environment. It is a local header included solely by `i2c-ibm_iic.c` in this file set.

## Integration Points

The register layout directly binds the driver to the IBM PPC 4xx IIC hardware ABI. `struct ibm_iic_private` is the common state carrier used by platform probe, adapter callbacks, waitqueue wakeups, direct control recovery, and interrupt setup.

## Risks

Because `struct iic_regs` maps hardware directly, field ordering and widths must match the controller exactly. The `volatile struct iic_regs __iomem *` style reflects legacy MMIO usage; accidental normal-memory assumptions would be unsafe. Bit definitions are shared across initialization, error recovery, and transfers, so incorrect masks can cause silent protocol faults.

## Test and Build Signals

The header is built indirectly with `CONFIG_I2C_IBM_IIC`. Signals are compile-time correctness of all register and bit references in `i2c-ibm_iic.c`, plus runtime confirmation that status bits, transfer counts, interrupt masks, and direct-control free-bus checks behave as expected on PPC 4xx hardware.
