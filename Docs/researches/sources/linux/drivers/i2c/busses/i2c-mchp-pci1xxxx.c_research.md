# Research: sources/linux/drivers/i2c/busses/i2c-mchp-pci1xxxx.c

## Purpose

This PCI driver exposes the I2C/SMBus controller embedded in Microchip PCI1xxxx PCIe switch/downstream functions. It uses the controller's host buffer and DMA-style engine to execute I2C messages, including transfers larger than the 128-byte hardware buffer by chunking.

## Important APIs/Data Structures

`struct pci1xxxx_i2c` contains transfer completion, in-progress flag for suspend coordination, adapter, BAR mapping, configured frequency, and per-transfer flags. The many register macros configure SMBus core timing, host-buffer control, interrupts, pad control, reset behavior, and general-purpose lock/frequency settings.

The algorithm provides `.xfer = pci1xxxx_i2c_xfer`, with quirks rejecting zero-length messages. Functionality includes I2C, protocol mangling, and common SMBus byte/word/block/process operations.

## Control Flow

Probe enables the PCI device, sets bus mastering, maps BAR0, initializes the controller, registers a shutdown action to disable pads/core, allocates one IRQ vector, requests the ISR, initializes the adapter, and registers it.

Initialization tries to take a system lock, reads a GPR frequency selector, configures 100 kHz, 400 kHz, or 1 MHz timing registers, enables pad control, selects direct mode, clears stale buffer-empty status, enables core registers, and enables SMBALERT pull-up.

Transfers mark `i2c_xfer_in_progress`, iterate messages, compute the 8-bit address, set STOP and SMBus block-read flags, then call read or write helpers. Reads enable ESO, clear flags, enable DMA termination interrupts, then for each chunk optionally send START and slave address, program MCU/write/read counts, enable auto-start-read for the first chunk, start DMA, wait up to one second for DMA termination, check completion/NACK bits, and copy data from the host buffer. Writes similarly chunk data, include the address in the first chunk, optionally send STOP on the last chunk, start DMA, and wait for completion.

## Dependencies

The driver depends on PCI managed resource APIs, interrupt vectors, completions, MMIO accessors, delay/sleep helpers, I2C core, SMBus definitions, and PM wake support.

## Integration Points

PCI IDs use EFAR vendor IDs for device functions `0xA003`, `0xA013`, `0xA023`, `0xA033`, and `0xA043`. Suspend marks the adapter suspended, waits for active transfers, enables SMBALERT wake, preserves core registers through D3 reset masking, and enables PCI wake. Resume clears wake status, disables wake interrupt, unmasks reset behavior, and resumes the adapter.

## Risks

The controller buffer is only 128 bytes, so off-by-one chunk sizing is critical, especially because the first write chunk includes the slave address. NACK is mapped to `-ETIMEDOUT` in read/write helpers, which may obscure address failure versus transport timeout. Register comments warn that some control registers are write-one-to-clear, so read-modify-write is unsafe for those paths. Suspend spins with sleeps until active transfers complete, so stuck transfer state can delay suspend.

## Test/Build Signals

Build signals include successful PCI driver compilation and no missing PCI/PM/I2C symbols. Runtime signals include BAR0 mapping, IRQ vector allocation, adapter registration named `"MCHP PCI1xxxx i2c adapter at ..."`, DMA termination interrupts completing reads/writes, successful chunked transfers above 128 bytes, and suspend/resume without active-transfer races.
