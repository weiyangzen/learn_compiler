# Research: sources/linux/drivers/memory/tegra/tegra20.c

## Purpose

This file describes and implements Tegra20 memory-controller support. It provides the memory-client table, hot-reset operations, interconnect aggregation, debugfs statistics collection, interrupt handling for MC faults, and the exported `tegra20_mc_soc` descriptor used by the shared Tegra MC driver.

## Important APIs/data structures

- `tegra20_mc_clients` lists Tegra20 memory clients by ID and name.
- `tegra20_mc_resets` maps reset IDs to MC control, status, reset, and bit fields.
- `tegra20_mc_reset_ops` implements hotreset assert/deassert, DMA block/unblock, DMA idle polling, and reset status checks.
- `tegra20_mc_icc_ops` translates ICC client IDs, tags display and VI clients as ISO, aggregates bandwidth with 300 percent ISO peak scaling, and leaves arbitration programming unchanged.
- `struct tegra20_mc_stat_gather`, `struct tegra20_mc_stat`, and `struct tegra20_mc_client_stat` model the two hardware statistics gatherers and per-client event percentages.
- `tegra20_mc_handle_irq()` decodes EMEM decode errors, invalid GART pages, and security violations.
- `tegra20_mc_soc` exports the full SoC descriptor.

## Control flow

The common MC core calls `tegra20_mc_probe()`, which creates a devm debugfs seqfile named `stats`. Reading that file serializes collection with `tegra20_mc_stat_lock`, samples hardware gatherers for pairs of clients, then gathers detailed event classes for active clients. Reset users call through `tegra20_mc_reset_ops`, which updates MC reset and DMA gating registers under `mc->lock`. MC interrupts enter `tegra20_mc_handle_irq()`, which reads the masked interrupt status, decodes the fault-specific status register, prints a ratelimited client/address/error message, and clears handled status bits.

## Dependencies

The file uses Linux bitfield, delay, mutex, OF, memory-allocation, and string helpers. Tegra20 memory constants come from `dt-bindings/memory/tegra20-mc.h`; common MC structure definitions, register constants, error names, and accessors come from `mc.h`. It depends on shared infrastructure to install the SoC descriptor, wire interrupts, create the debugfs root, and expose reset and ICC providers.

## Integration points

The SoC descriptor connects this file to the common Tegra MC platform driver. Reset operations integrate with MC reset-controller consumers. ICC operations integrate memory clients with Linux interconnect requests and the companion Tegra20 EMC driver. The `stats` debugfs file provides runtime visibility into memory-client behavior. Interrupt handling integrates with the shared MC IRQ registration through `.handle_irq`.

## Risks

Statistics collection temporarily reprograms shared MC gather registers and uses a global mutex, so concurrent readers serialize but hardware state is still sampled over time. The stats code processes clients in pairs and allocates `num_clients + 1` entries to safely handle an odd final client. Interrupt decoding indexes `mc->soc->clients[id]`; if hardware reports an unexpected client ID beyond the table, that would be unsafe unless masked elsewhere. ICC ISO detection is string-based for names starting with `"display"` or `"vi"`, which makes client naming part of bandwidth behavior.

## Test/build signals

Build coverage should include Tegra20 MC support with debugfs and interconnect enabled. Runtime tests should read the MC `stats` debugfs file under load, exercise reset consumers, submit ICC bandwidth requests for display/VI and non-ISO clients, and inject or observe MC errors to confirm ratelimited decoding. Probe should expose 32-bit addressing, a 0x3f client ID mask, the Tegra20 interrupt mask, and the Tegra20 reset table through the common MC core.
