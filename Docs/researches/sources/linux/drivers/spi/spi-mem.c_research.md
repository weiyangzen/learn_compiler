# Research: sources/linux/drivers/spi/spi-mem.c

## Purpose
`spi-mem.c` implements the SPI memory framework used by SPI NOR/NAND and memory-like devices. It validates `spi_mem_op` operations, dispatches optimized controller `mem_ops`, falls back to regular SPI messages, manages direct mappings, polls status registers, and registers `spi_mem_driver` wrappers.

## Important APIs/data structures
- Exported helpers include DMA map/unmap, `spi_mem_default_supports_op`, `spi_mem_supports_op`, `spi_mem_exec_op`, `spi_mem_get_name`, `spi_mem_adjust_op_size`, `spi_mem_adjust_op_freq`, `spi_mem_calc_op_duration`, dirmap create/destroy/read/write devm variants, `spi_mem_poll_status`, and driver register/unregister functions.
- `struct spi_mem_op`, `struct spi_mem`, `struct spi_mem_dirmap_desc`, and controller `mem_ops` are the core contracts.
- Access serialization uses SPI controller queue flush, runtime PM, `bus_lock_mutex`, and `io_mutex`.
- Tracepoints are enabled with `CREATE_TRACE_POINTS` for SPI memory operations.

## Control flow
Callers validate operation support through `spi_mem_supports_op()`, which adjusts max frequency, checks bus widths, DTR/ECC/per-op-frequency requirements, DMA-safe buffers, and controller-specific `supports_op`. Execution first tries `ctlr->mem_ops->exec_op()` under locked access if no CS GPIO prevents it. If unsupported, it builds up to four regular `spi_transfer` objects for command, address, dummy, and data phases and runs `spi_sync()`. Direct mappings try controller dirmap hooks and otherwise use repeated exec-op fallback. Polling status prefers controller `poll_status`, then repeatedly executes a read-status op until mask/match or timeout. Driver registration wraps SPI driver probe/remove/shutdown with `struct spi_mem` allocation and name resolution.

## Dependencies
The file depends on SPI core internals, DMA engine scatterlist helpers, runtime PM, iopoll, scheduler stack checks for DMA safety, and trace events. Source-visible linkage is through many `EXPORT_SYMBOL_GPL()` APIs for controller helpers, memory operation execution, direct mapping, polling, and driver registration.

## Integration points
Controller drivers integrate by filling `spi_controller->mem_ops` and optional `mem_caps`. Memory protocol drivers integrate through `spi_mem_driver_register_with_owner()`. The fallback path lets memory drivers work over ordinary SPI controllers when operation shape is supported by mode bits and message size.

## Risks
Buffers for data phases must not be stack memory; the code warns and rejects stack buffers. Optimized controller paths are skipped when chip select uses a GPIO, potentially changing performance and behavior. `spi_mem_supports_op()` casts away const to adjust frequency, so callers should expect `max_freq` normalization. Direct-map fallback can return partial sizes and callers must loop.

## Test/build signals
Source-level build signals include the SPI memory exported symbols, tracepoint creation, and references to SPI core internals. Runtime signals include trace events around optimized operations, SPI statistics updates, `-EOPNOTSUPP` fallback behavior, dirmap read/write partial returns, and poll status timeout behavior. SPI NOR/NAND probe and read/write tests are the strongest integration signals.
