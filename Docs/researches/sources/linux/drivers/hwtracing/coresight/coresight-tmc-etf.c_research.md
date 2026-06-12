# Research: sources/linux/drivers/hwtracing/coresight/coresight-tmc-etf.c

## Purpose
Implements ETB and ETF-specific CoreSight TMC behavior. It supports circular-buffer sink operation for sysfs and perf, hardware FIFO link operation for ETF, buffer extraction, perf AUX buffer updates, and panic-time synchronization into reserved crash memory.

## Important APIs/data structures
Defines `tmc_etb_cs_ops` and `tmc_etf_cs_ops`. Key functions include `tmc_enable_etf_sink()`, `tmc_disable_etf_sink()`, `tmc_enable_etf_link()`, `tmc_disable_etf_link()`, `tmc_alloc_etf_buffer()`, `tmc_update_etf_buffer()`, `tmc_panic_sync_etf()`, `tmc_read_prepare_etb()`, and `tmc_read_unprepare_etb()`. Perf buffering uses `struct cs_buffers` from `coresight-priv.h`.

## Control flow
ETB sink enable claims the device, waits for ready, programs circular-buffer mode, formatter/trigger control, trigger counter, and capture enable. ETF link enable programs hardware FIFO mode. Sysfs sink enable allocates or clears `drvdata->buf`, prevents concurrent reads, and reference-counts repeated users. Perf enable binds the sink to one PID, initializes AUX buffer cursor state, and enables hardware only for the first user. Buffer update flushes/stops hardware, computes readable bytes from RRP/RWP/status, handles wrap/truncation, copies words to perf pages, inserts barrier packets on loss, and optionally re-enables hardware.

## Dependencies
Depends on common TMC helpers from `coresight-tmc-core.c`, TMC register definitions, CoreSight claim/lock/mode helpers, perf AUX APIs through `coresight-etm-perf.h`, circular buffer math, atomics/local counters, and crash metadata helpers declared in the TMC header.

## Integration points
Used by `coresight-tmc-core.c` when `CORESIGHT_DEVID` reports ETB or ETF. ETB registers only sink ops; ETF registers both sink and FIFO link ops plus panic sync ops.

## Risks
Reads are blocked while tracing is in incompatible modes, and tracing is blocked while `drvdata->reading` is true. Perf mode is restricted to one monitored PID per sink. Buffer-size mismatches can force truncation; barrier packets are inserted to mark loss. `tmc_disable_etf_link()` silently returns if a read is active, leaving state unchanged for the caller to handle at a higher level.

## Test/build signals
Runtime signals include successful sysfs ETB/ETF enable, readable `/dev/tmc_*` data, perf AUX capture with correct truncation flags, hardware FIFO link traversal for ETF, and valid panic crash-data metadata when reserved buffers are configured.
