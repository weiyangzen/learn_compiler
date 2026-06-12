# Research: sources/linux/drivers/spi/spi-tegra210-quad.c

## Purpose
`spi-tegra210-quad.c` implements NVIDIA Tegra QSPI controller support for Tegra210, Tegra186/194, Tegra234, and Tegra241-class hardware. It supports half-duplex SPI/QSPI transfers, single/dual/quad widths, packed PIO and DMA paths, combined command/address/data sequences for suitable controllers, TPM wait-poll support, OF and ACPI matching, runtime autosuspend, and threaded IRQ completion.

## Important APIs/Data Structures
`struct tegra_qspi_soc_data` describes SoC capabilities: combined-sequence support, TPM support, external DMA availability, and chip-select count. `struct tegra_qspi` stores controller state including device/host, spinlock, clock, MMIO/physical base, IRQ, transfer positions, packing state, DMA buffers/channels/descriptors, status registers, command/timing caches, dummy cycles, completion, active transfer, and SoC data. `struct tegra_qspi_client_data` holds optional tap delays.

Important callbacks are `tegra_qspi_setup()` and `tegra_qspi_transfer_one_message()`. Transfer helpers calculate chunking, fill/drain FIFOs, map/unmap packed client buffers, use external DMA channels or internal DMA-address registers, start PIO/DMA, stop PIO/DMA on timeout, and build combined-sequence command/address configs.

## Control Flow
Probe allocates a managed SPI host, configures mode bits, half-duplex flag, BPW masks, setup and message callbacks, gets match data, maps MMIO, gets IRQ and optional non-ACPI clock, initializes DMA resources, enables runtime autosuspend, resets the device, writes default command state, requests a threaded IRQ, and registers the controller.

Message transfer selects combined sequence if the message shape and SoC allow it; otherwise it uses the non-combined path. Non-combined transfers optionally fold a following dummy transfer into QSPI dummy cycles, prepare command state, start a PIO or DMA chunk, wait for completion, run a timeout fallback that checks whether hardware completed despite a late/lost IRQ, handles errors, updates actual length, and applies CS-change rules. Combined sequence validates command/address/dummy/data phases, programs command/address value/config registers, enables combined mode, and transfers the data phase. The IRQ thread validates `curr_xfer`, snapshots FIFO status, clears/masks IRQs, then calls CPU or DMA handlers outside the lock.

## Dependencies
The driver depends on SPI core, platform, OF/ACPI/property APIs, MMIO, iopoll helpers, IRQ threading, DMAengine, DMA mapping, completions, spinlocks, clocks, runtime PM, sizes helpers, and optional ACPI runtime behavior.

## Integration Points
OF compatibles include `nvidia,tegra210-qspi`, `nvidia,tegra186-qspi`, `nvidia,tegra194-qspi`, `nvidia,tegra234-qspi`, and `nvidia,tegra241-qspi`; ACPI IDs map to the same SoC data families. The host advertises SPI mode 0/3, CS_HIGH, dual/quad TX/RX, half-duplex operation, 8/16/32 BPW, chip-select count from SoC data, and runtime PM autosuspend.

## Risks
This snapshot shows likely build issues: macros `QSPI_COMMAND_VALUE_SET(X)` and `QSPI_ADDRESS_VALUE_SET(X)` reference lowercase `x` internally, and `QSPI_GLOBAL_CONFIG` uses `0X1a4`; the uppercase hex is valid, but the macro parameter mismatch is not if used. The code also has duplicated transfer status assignment in combined-sequence exit. Packed DMA mapping/unmapping is subtle because packed mode maps client buffers directly, while unpacked mode uses bounce buffers. Late IRQ handling is intentionally defensive but relies on careful `curr_xfer` locking. Internal DMA versus external DMA paths differ by SoC data, so capability mismatches can break large transfers.

## Test/Build Signals
Build tests should compile all OF/ACPI match paths and combined-sequence helpers. Runtime tests should cover PIO and DMA, external and internal DMA-capable SoCs, single/dual/quad reads and writes, dummy-cycle folding, combined command/address/dummy/data messages, timeout fallback on delayed IRQ, TPM wait-poll-capable SoCs, ACPI systems without runtime clock control, runtime autosuspend/resume, and Tegra241 multi-CS behavior.
