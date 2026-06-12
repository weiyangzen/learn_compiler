# Research: sources/linux/drivers/net/ethernet/sfc/siena/efx_channels.h

## Purpose
`efx_channels.h` declares the Siena channel, interrupt, event queue, and NAPI lifecycle API exported by `efx_channels.c` to the rest of the driver.

## Important APIs/data structures
The header exposes global configuration variables `efx_siena_interrupt_mode` and `efx_siena_rss_cpus`. It declares interrupt probing/removal/enabling/disabling, affinity setup/clear, event queue start/stop, channel reallocation, channel naming, init/probe/set/remove/fini/start/stop, NAPI init/fini, and a dummy channel operation.

The declarations operate primarily on `struct efx_nic` and `struct efx_channel` from `net_driver.h`.

## Control flow
This header encodes the expected lifecycle order: initialize channel structures, probe interrupts, set channels, probe channels, initialize NAPI, enable interrupts, start channels, then reverse those phases during stop/remove. Ring reallocation uses `efx_siena_realloc_channels()` while the device is quiesced.

## Dependencies
It depends on `net_driver.h` for Siena driver structures and constants. Implementations depend on Linux interrupt, NAPI, and queue APIs but those are hidden from callers.

## Integration points
`efx.c` uses these declarations during PCI probe/remove and netdevice open/close. `efx_common.c` uses start/stop helpers for datapath and reset transitions. Ettool ring sizing uses the reallocation entry point.

## Risks
Callers must maintain lifecycle ordering; for example, starting channels before event queues or disabling interrupts before quiescing users can race with NAPI and DMA completions. The public globals are module-parameter-backed settings and should be treated as early configuration, not dynamic runtime controls.

## Test/build signals
Compilation verifies function signatures shared across driver files. Runtime signals include successful interrupt setup, channel naming in IRQ contexts, netdev queue counts, NAPI operation, and clean channel teardown.
