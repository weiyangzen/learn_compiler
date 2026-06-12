# Research: sources/linux/include/linux/spi/spi.h

## Purpose
This is the central Linux SPI core header. It defines the SPI bus, device, driver, controller, transfer, message, board-info, statistics, delay, queueing, registration, synchronous/asynchronous transfer, DMA, timestamping, multi-chip-select, multi-lane, memory-operation, and offload integration contracts.

## Important APIs/data structures
Core objects are `spi_device`, `spi_driver`, `spi_controller`, `spi_transfer`, `spi_message`, `spi_board_info`, `spi_statistics`, `spi_delay`, `spi_res`, and `spi_replaced_transfers`. Registration helpers include `spi_register_driver()`, `module_spi_driver()`, controller allocation/registration helpers, board/device creation helpers, and ACPI/OF lookup helpers. Transfer APIs include `spi_setup()`, `spi_async()`, `spi_sync()`, `spi_sync_transfer()`, `spi_write()`, `spi_read()`, `spi_write_then_read()`, `spi_w8r8()`, `spi_w8r16()`, and `spi_w8r16be()`. Controller callbacks cover setup, chip-select timing, transfer queueing, DMA eligibility, transfer/message preparation, `transfer_one`, error handling, target abort, memory ops, and offload get/put.

## Control flow
Controller drivers allocate a `spi_controller`, fill capability fields and callbacks, then register it. SPI devices are created from firmware, board info, or dynamic calls and bind to `spi_driver` probe/remove callbacks. Protocol drivers create `spi_message` objects containing ordered `spi_transfer` entries and submit them through async or sync APIs. The core either calls a controller's direct `transfer()` method or uses the queued pump and generic `transfer_one_message()`/`transfer_one()` path. Completion updates message status/actual length and invokes callbacks. Synchronous helpers layer on top of async completion and sleep until done.

## Dependencies
The header depends on ACPI, device model, GPIO descriptors, completions, kthreads, module device tables, overflow helpers, scatterlists, slab allocation, per-CPU u64 statistics, UAPI SPI mode definitions, DMA channel forward declarations, PTP timestamp types, SPI memory types, and SPI offload types.

## Integration points
It is the integration hub between SPI controller drivers, SPI peripheral/protocol drivers, firmware enumeration, board files, DMA mapping, GPIO chip-select handling, runtime PM, PTP timestamping, SPI memory operations, target/slave mode, and offload providers.

## Risks
`SPI_MODE_KERNEL_MASK` must not overlap UAPI mode bits, enforced by `static_assert`. Message and transfer storage remains owned by the submitting protocol driver until completion, so premature freeing is unsafe. Controller callbacks have strict context rules: `transfer()` may not sleep, while many sync APIs require sleepable context. Chip-select behavior across `cs_change`, multi-CS masks, GPIO descriptors, and native CS fallback must be consistent. DMA mapping and PTP timestamp fields require controller support and careful lifetime handling.

## Test/build signals
Build signals include controller and protocol drivers compiling across `CONFIG_SPI`, `CONFIG_OF`, `CONFIG_ACPI`, and `CONFIG_SPI_SLAVE` combinations. Runtime signals include controller registration, device binding, valid mode/bits-per-word checks, async and sync transfer completion, queue draining, DMA fallback, chip-select timing, statistics updates, and clean unregister paths.
