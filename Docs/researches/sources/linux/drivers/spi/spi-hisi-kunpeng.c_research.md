# Research: sources/linux/drivers/spi/spi-hisi-kunpeng.c

## Purpose
HiSilicon Kunpeng SPI host controller driver for ACPI device `HISI03E1`. It is an interrupt-driven FIFO controller derived conceptually from the DesignWare SPI core model.

## Important APIs/Data Structures
- `struct hisi_spi` holds MMIO base, IRQ, FIFO length, current TX/RX pointers and word counters, bytes-per-word state, and debugfs register set.
- `struct hisi_chip_data` is per-SPI-device controller data storing cached control register bits, effective speed, and computed pre/post clock dividers.
- Register fields cover chip select, control, enable, FIFO thresholds, interrupt mask/status/clear, data in/out, status, and version.
- SPI core hooks: `setup`, `cleanup`, `transfer_one`, and `handle_err`.

## Control Flow
- `hisi_spi_probe()` allocates a host, maps registers, reads `spi-max-frequency` and optional `num-cs`, configures host modes and speed limits, initializes hardware, requests IRQ, registers the controller, then creates debugfs register views.
- `hisi_spi_setup()` allocates per-device `hisi_chip_data` and precomputes mode bits for CPOL/CPHA/LOOP.
- `hisi_spi_transfer_one()` calculates effective speed/dividers, writes the control register, flushes RX FIFO, sets transfer pointers and counters, enables interrupts, and enables the controller.
- `hisi_spi_irq()` handles overflow errors, drains RX FIFO, fills TX FIFO on TX interrupt, and finalizes when all receive words are complete.
- `hisi_spi_handle_err()` disables the controller and sleeps briefly to let any in-flight timeout IRQ finish.

## Dependencies
- Depends on ACPI platform enumeration, SPI core, MMIO, interrupts, debugfs, and firmware property `spi-max-frequency`.
- Uses `FIELD_PREP()`/bitfield helpers for register composition.

## Integration Points
- Registers platform driver `hisi-kunpeng-spi` with ACPI match `HISI03E1`.
- Exposes GPIO descriptor support, CPOL/CPHA/CS_HIGH/LOOP, 4-32 bits per word, and computed min/max speed limits.
- Provides debugfs directory `hisi_spi<bus_num>` with register dumps.

## Risks
- Transfer counters are word counts computed as `len / n_bytes`; non-multiple lengths are not explicitly rejected here.
- Interrupt completion is based on receive length, so TX-only and RX-only behavior depends on dummy data semantics from the SPI core.
- Clock divider calculation forces even dividers and clamps max, which can produce effective speeds below request.
- Debugfs creation failure is non-fatal, so register visibility may be absent during diagnostics.

## Test/Build Signals
- Build requires SPI, ACPI platform support, IRQ, and debugfs for register reporting.
- Probe tests should validate `spi-max-frequency`, max speed nonzero, IRQ registration, and debugfs creation.
- Runtime tests should cover CPOL/CPHA/LOOP, 8/16/32-bit words, odd requested speeds, FIFO overflow handling, controller timeout/error cleanup, and ACPI enumeration.
