# Research: sources/linux/drivers/spi/spi-sprd-adi.c

## Purpose
Implements the Spreadtrum ADI controller as a special SPI host used to access PMIC-style analog/digital interface slave registers. It provides register read/write transfers, optional hardware-spinlock serialization, hardware channel setup, and restart/watchdog integration for supported SoCs.

## Important APIs/data structures
`struct sprd_adi` contains the SPI controller, device, ADI MMIO base, optional hardware spinlock, virtual/physical slave register windows, and SoC data. `struct sprd_adi_data` describes slave offset/address size, readback validation, restart handler, and watchdog reset setup. `sprd_adi_read()` and `sprd_adi_write()` implement the actual register access; `sprd_adi_transfer_one()` adapts SPI transfers to a register read or write command.

## Control flow
Probe validates the OF node, selects SoC data, allocates a SPI host, maps the controller, computes slave register windows, optionally acquires a hardware spinlock ID, initializes ADI channel priority and hardware-channel registers from `sprd,hw-channels`, optionally sets PMIC watchdog reset mode, and registers the SPI controller. Transfers are half-duplex: an RX transfer treats the initial `u32` in `rx_buf` as the register address, performs an ADI read, and overwrites it with the value; a TX transfer expects two `u32` words for register and value. Reads lock the hardware spinlock, validate address range, write `REG_ADI_RD_CMD`, poll `BIT_RD_CMD_BUSY`, optionally validate the returned address bits, and return the 16-bit data field. Writes lock, validate address, drain the write FIFO, wait for room, and write through the slave virtual window. Restart handlers program PMIC reset-status and watchdog registers, then wait for reset.

## Dependencies
Depends on SPI controller APIs, OF platform data, MMIO accessors, optional `CONFIG_HWSPINLOCK`, reboot/sys-off APIs, and PMIC watchdog register conventions. The SPI abstraction is narrow: it is a transport for ADI register operations rather than a generic byte-stream SPI bus.

## Integration points
Device-tree compatibles include `sprd,sc9860-adi`, `sprd,sc9863-adi`, and `sprd,ums512-adi`. The controller's child count becomes `num_chipselect`, and the half-duplex SPI controller can host PMIC/regulator/RTC/charger-style children that know this ADI transfer contract. SC9860 also registers a restart handler via `devm_register_restart_handler()`.

## Risks
The transfer ABI relies on callers placing register addresses and values in `u32` buffers; generic SPI clients expecting byte streams will not work correctly. Polling loops use fixed iteration counts rather than time-based sleeps, so behavior can vary with CPU speed or contention. Hardware-spinlock absence is accepted when no lock is supplied, which may be unsafe on systems where another processor also accesses ADI. Restart programming is SoC/PMIC-specific and can reset the system if misused.

## Test/build signals
Build signals include SPI host support, OF, optional hardware spinlock, and restart-handler APIs. Runtime confidence comes from PMIC register read/write tests, address-boundary rejection, readback address validation on r2/r3 variants, multi-processor contention tests when hwspinlock is present, hardware-channel DT programming, and controlled restart-mode tests on SC9860 hardware.
