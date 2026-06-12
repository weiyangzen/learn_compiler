# Research: sources/linux/drivers/spi/spi-hisi-sfc-v3xx.c

## Purpose
HiSilicon SFC V3XX SPI NOR flash controller driver using `spi-mem` for hi16xx-class chipsets. It supports standard, dual, and quad memory operations through a command engine with either IRQ completion or polling.

## Important APIs/Data Structures
- `struct hisi_sfc_v3xx_host` stores MMIO base, max data-buffer dwords, optional IRQ/completion, address mode, and device pointer.
- `hisi_sfc_v3xx_mem_ops` implements `.adjust_op_size`, `.supports_op`, and `.exec_op`.
- `hisi_sfc_v3xx_io_modes` maps command/address/data bus-width combinations to hardware mode bits.
- DMI quirk table can force quad buswidth override bits for specific Huawei systems.

## Control Flow
- Module init runs DMI quirks before registering the platform driver.
- `hisi_sfc_v3xx_probe()` allocates a host, maps registers, optionally requests an IRQ, reads global address mode and hardware version, chooses buffer depth, then registers the SPI controller.
- `hisi_sfc_v3xx_adjust_op_size()` limits operation size to hardware data buffer capacity and splits leading unaligned reads/writes.
- `hisi_sfc_v3xx_supports_op()` rejects bus widths above quad and address lengths that do not match the controller's 3-byte or 4-byte address mode.
- `hisi_sfc_v3xx_generic_exec_op()` writes outgoing data, starts the command, waits by IRQ or polling, checks raw interrupt status, and reads incoming data.
- `hisi_sfc_v3xx_isr()` disables interrupts and completes the pending operation.

## Dependencies
- Depends on SPI core, `spi-mem`, ACPI match `HISI0341`, DMI, platform MMIO, optional IRQ, and I/O polling helpers.
- Relies on hardware DATABUF registers requiring 32-bit accesses, using `__ioread32_copy()`/`__iowrite32_copy()` where possible.

## Integration Points
- Registers platform driver `hisi-sfc-v3xx`; creates a `spi_mem` controller with one chip select.
- Integrates with SPI NOR via memory operations rather than generic SPI transfers.
- Uses `buswidth_override_bits` to compensate for ACPI firmware that cannot describe device bus width on listed systems.

## Risks
- Completion handling calls `hisi_sfc_v3xx_handle_completion()` even if IRQ wait/polling timed out; final return collapses many cases to `-EIO`.
- `host->completion` is transient and shared with ISR; ordering around disabling interrupts and `synchronize_irq()` is critical.
- Unsupported bus-width combinations return table errors; future SPI NOR op templates need to match the table.
- Address mode is read-only hardware state, so attached flash operations with mismatched 3/4-byte addressing are rejected.

## Test/Build Signals
- Build requires SPI_MEM, ACPI platform support, DMI, and interrupt/polling helpers.
- Probe signals include optional IRQ fallback to polling, hardware version determining 16 versus 64 dword buffer, and address mode detection.
- Runtime tests should cover IRQ and polling paths, aligned and unaligned data buffers, standard/dual/quad reads and writes, protected-address errors, page-program errors, and DMI buswidth override systems.
