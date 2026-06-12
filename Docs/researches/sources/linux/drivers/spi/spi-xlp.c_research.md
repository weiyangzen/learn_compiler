# Research: sources/linux/drivers/spi/spi-xlp.c

## Purpose
This file implements the Netlogic/Broadcom XLP SPI controller driver. It registers a platform SPI host, configures per-chip-select hardware registers, and performs interrupt-driven FIFO transfers split into hardware-safe chunks.

## Important APIs/Data Structures
`struct xlp_spi_priv` holds the device for logging, MMIO base, active TX/RX pointers and lengths, overflow/underflow counters, current chip select, SPI input clock, whether command-continuation should keep CS active, and a completion. Register definitions cover per-CS config/divider/command/status/FIFO registers and global system control.

Important functions include `xlp_spi_setup()` for divider and mode programming, `xlp_spi_transfer_one()` for SPI core integration, `xlp_spi_xfer_block()` for one hardware command, `xlp_spi_interrupt()` for FIFO and completion handling, and `xlp_spi_sysctl_setup()` for global reset/power setup.

## Control Flow
Probe allocates private state, maps MMIO, requests the IRQ, reads the SPI clock rate, allocates a SPI host, sets four chip selects, CPOL/CPHA/CS_HIGH modes, setup and transfer callbacks, initializes the completion, attaches private data, resets/enables the SPI system controller, and registers the controller.

Device setup computes the divider from `spi->max_speed_hz`, clamps it to hardware limits, writes FIFO thresholds, and programs CPHA/CPOL/CS polarity/LSB-first/TX-MOSI/RX-MISO bits. Each SPI transfer chooses the active chip select and whether to continue CS based on whether this is the last transfer in the message. Data is split into blocks of at most `XLP_SPI_XFER_SIZE` bytes because the hardware can transfer only 28 bytes reliably per command. Each block fills TX FIFO, writes a command for TX, RX, or full duplex, enables relevant interrupts, waits up to one second for completion, disables interrupts, and reports timeout or FIFO errors.

The IRQ handler reads per-CS status, fills TX FIFO on TX threshold interrupts, drains RX FIFO on RX threshold interrupts, counts underflow/overflow bits, clears status by writing it back, and completes the block when transfer-done is set.

## Dependencies
The driver depends on platform devices, ACPI matching, clocks, IRQs, completions, MMIO accessors, and the SPI core `transfer_one` API.

## Integration Points
It binds as platform driver `xlp-spi` and has ACPI IDs `BRCM900D` and `CAV900D`. The controller exposes four chip selects and CPOL/CPHA/CS_HIGH mode bits. Hardware register spacing uses `SPI_CS_OFFSET`, so all normal SPI registers are per-chip-select while `XLP_SPI_SYSCTRL` is global.

## Risks
All transfers are serialized through one shared private state, so interrupt status must correspond to the currently active chip select. The block wait has a fixed one-second timeout. FIFO error counters are logged but `xlp_spi_xfer_block()` still returns the transferred length unless timeout occurs, so higher layers may not see overflow/underflow as a failed transfer. Very large transfers depend on correct 28-byte chunk continuation to preserve chip select. Clock acquisition is mandatory and there is no remove callback beyond managed resource cleanup.

## Test/Build Signals
Build coverage needs platform, ACPI, clock, IRQ, and SPI core support. Runtime signals include successful ACPI/platform binding, clock-rate discovery, controller registration, per-mode setup programming, TX-only/RX-only/full-duplex transfers across one and multiple 28-byte chunks, transfer timeout reporting when IRQs fail, and absence of underflow/overflow logs under load.
