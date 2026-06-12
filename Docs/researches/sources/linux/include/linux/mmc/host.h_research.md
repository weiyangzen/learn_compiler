# Research: sources/linux/include/linux/mmc/host.h

## Purpose
This header defines the host-controller side of the MMC subsystem: bus electrical state, host capabilities, host callbacks, command queue hooks, slot handling, regulator supply state, and the `struct mmc_host` aggregate.

## Important APIs/data structures
- `struct mmc_ios` records current bus clock, voltage, power mode, bus mode, chip select, bus width, timing mode, signal voltage, secondary PHY voltage, driver type, and enhanced strobe.
- `struct mmc_host_ops` is the host driver callback table for requests, atomic requests, I/O setup, card detect/write protect, SDIO IRQs, tuning, voltage switching, HS400 transitions, hardware reset, SD Express, and UHS-II control.
- `struct mmc_cqe_ops` defines command queue engine enable/disable, request, post-request, idle, timeout, and recovery operations.
- `struct mmc_host` stores device identity, capabilities (`caps`, `caps2`), OCR/current limits, UHS-II caps, PM caps/flags, request size limits, locking/claiming state, retune state, attached card, detect work, slot data, SDIO IRQ state, regulators, debugfs, CQE/crypto/HSQ state, error stats, and private host data.
- Helper APIs allocate/register/remove/free hosts, parse DT voltage/phase, access private data, signal card detect and SDIO IRQs, set regulators, query PM/removable/timing state, mark retune, compute DMA direction, and send tuning/status commands.

## Control flow
A host driver allocates a host, fills callbacks and capabilities, parses platform data, and calls `mmc_add_host()`. The core claims the host, updates `mmc_ios` through `set_ios()`, submits `mmc_request` objects through `request()` or CQE hooks, and completes them with `mmc_request_done()` or `mmc_cqe_request_done()`. Detection work handles card insertion/removal, retune state is set and consumed around transfers, and PM flags coordinate suspend behavior.

## Dependencies
The header depends on scheduler, device model, fault injection, debugfs, MMC core/card/PM headers, DMA direction helpers, block crypto profile, and UHS-II constants. It forward-declares regulator, power sequence, notifier, and device-node types.

## Integration points
Host drivers implement `mmc_host_ops` and optionally `mmc_cqe_ops`; the MMC core owns lifecycle and request orchestration. The block layer interacts through request completion, SDIO through IRQ and power flags, regulators through supply helpers, DT through parse helpers, and debugfs through error statistics.

## Risks
Capability bits must accurately represent hardware, or the core can select unsupported voltages, widths, timings, command queue, crypto, SD Express, or UHS-II modes. Callback context rules matter: some operations can sleep while atomic requests cannot. Retune, CQE recovery, SDIO IRQ threading, and regulator state are concurrency-sensitive.

## Test/build signals
Build with host drivers covering PIO, DMA, CQE, SDIO IRQ, regulator, crypto, UHS-II, and SD Express features. Runtime coverage should include add/remove host, card detect, suspend/resume, voltage switching, HS/HS200/HS400/UHS modes, retuning, CQE timeout recovery, SDIO IRQ wake, fault injection, and debugfs error stats.
