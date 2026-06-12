# Research: sources/linux/drivers/i2c/busses/i2c-pasemi-core.c

## Purpose
`i2c-pasemi-core.c` implements the shared PA Semi PWRficient SMBus/I2C controller logic. It programs controller FIFOs, supports raw I2C and SMBus transactions, handles polling or optional IRQ completion, resets/clears hardware on errors, and exports common probe and IRQ helpers for frontend drivers.

## Important APIs/Data Structures
The file operates on `struct pasemi_smbus` from `i2c-pasemi-core.h`. Important helpers are `reg_read()`, `reg_write()`, `pasemi_reset()`, `pasemi_smb_clear()`, `pasemi_smb_waitready()`, `pasemi_i2c_xfer_msg()`, `pasemi_i2c_xfer()`, `pasemi_smb_xfer()`, `pasemi_i2c_common_probe()`, and `pasemi_irq_handler()`.

The adapter algorithm provides raw I2C transfer, SMBus transfer, and functionality for quick, byte, byte data, word data, block data, process call, block process call, and I2C.

## Control Flow
Before each transfer, `pasemi_smb_clear()` waits for bus idle, checks error/FIFO status, resets if needed, and clears status flags. Raw I2C messages push START/address and data/read descriptors into the TX FIFO, optionally adding STOP on the last message, then wait for completion on read or final write. SMBus transfer builds protocol-specific FIFO sequences for each supported SMBus command, waits for completion, and drains RX FIFO into the SMBus data union for reads.

`pasemi_smb_waitready()` either waits for `irq_completion` with interrupt mask bits enabled or polls `REG_SMSTA` until transfer end. It maps controller timeout, peripheral timeout, stuck bus, arbitration loss, and NACK to errno values. `pasemi_i2c_common_probe()` initializes the adapter, optional hardware revision, interrupt mask, controller reset, and devm adapter registration. The exported IRQ handler masks interrupts and completes the waiter.

## Dependencies
The core depends on MMIO accessors, I2C and SMBus core APIs, completions, polling helpers, delays, and module exports. Frontends must provide the mapped `ioaddr`, device pointer, clock divider, hardware revision semantics, adapter class if desired, and optional IRQ setup.

## Integration Points
`pasemi_i2c_common_probe()` and `pasemi_irq_handler()` are exported for PCI or other bus-specific frontends. The adapter is named from the parent device and uses `adapter.algo_data` to point back to `struct pasemi_smbus`.

## Risks
SMBus block read and block process call read the first length byte before the main wait sequence is fully intuitive; FIFO and hardware behavior must be preserved. Error paths reset the controller, which is important for stuck FIFO/status bits. IRQ mode is present in the core but the PCI frontend sets `use_irq` to zero, so IRQ paths need separate frontend coverage. Hardware revision controls the `CTL_EN` bit, and PCI original controllers use a sentinel revision with no revision register.

## Test/Build Signals
Build with the core and at least one frontend. Runtime validation includes adapter registration, raw multi-message I2C writes/reads, SMBus quick/byte/word/block/process-call/block-process-call operations, polling completion, optional IRQ completion when a frontend enables it, NACK/timeout/arbitration loss mapping, and reset recovery after FIFO or status errors.
