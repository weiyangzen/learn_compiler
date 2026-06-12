# Research: sources/linux/drivers/cache/sifive_ccache.c

## Purpose
This driver supports the SiFive composable cache controller and compatible derivatives. It exposes ECC error interrupts, optional nonstandard cache-flush operations for noncoherent DMA, cacheinfo sysfs metadata, and optional debugfs error injection.

## Important APIs/Data Structures
- Global state: `ccache_base`, `g_irq[]`, `ccache_cache_ops`, and `level`.
- Error notifier API: `register_sifive_ccache_error_notifier()` / `unregister_sifive_ccache_error_notifier()`.
- Optional DMA maintenance backend: `ccache_flush_range()` and `ccache_mgmt_ops`.
- Sysfs/cacheinfo integration: `number_of_ways_enabled_show()`, `ccache_get_priv_group()`.
- Interrupt path: `ccache_int_handler()`.
- Lifecycle: `sifive_ccache_init()` and platform probe `sifive_ccache_probe()`.

## Control Flow
- `arch_initcall(sifive_ccache_init)` finds the first matching cache node, maps registers, reads `cache-level`, optionally registers nonstandard cache ops for quirked compatibles, logs cache geometry, installs cacheinfo hooks, optionally creates debugfs files, and finally registers the platform driver.
- Platform probe requests the ECC interrupt lines described by the device and skips known-broken interrupt types for specific quirks.
- ECC interrupts read address/count registers, clear the interrupt by reading the count register, notify registered listeners, and panic on uncorrectable directory ECC failure.
- If `CONFIG_RISCV_NONSTANDARD_CACHE_OPS` is enabled and the compatible requires it, flush callbacks iterate over 64-byte lines and write flush commands to the controller.

## Dependencies
- OF address and IRQ parsing, platform driver core, debugfs, device attributes, and atomic notifier chains.
- RISC-V cacheinfo and noncoherent DMA frameworks.
- Public notifier interface declared in `<soc/sifive/sifive_ccache.h>`.

## Integration Points
- Consumers can subscribe to ECC events through the exported notifier-chain API.
- RISC-V cacheinfo uses `get_priv_group` to expose a private `number_of_ways_enabled` attribute for the matching cache level.
- Noncoherent DMA support is conditionally integrated by registering `riscv_nonstd_cache_ops`.
- DT compatible strings also carry quirk data that changes runtime behavior.

## Risks
- Much of the driver is global rather than per-device, so it assumes a single relevant controller instance.
- Uncorrectable directory ECC triggers `panic()`, which is intentional but high impact.
- The optional flush path depends on controller-specific quirks and line-size assumptions.
- Debugfs error injection can deliberately create ECC faults and should remain development-only.

## Test/Build Signals
- Build signal: `arch_initcall` plus `CONFIG_SIFIVE_CCACHE`; optional branches depend on `CONFIG_RISCV_NONSTANDARD_CACHE_OPS` and `CONFIG_DEBUG_FS`.
- Boot signal: `ccache_config_read()` logs banks/ways/sets/block size and enabled ways.
- Runtime signal: sysfs should expose `number_of_ways_enabled`, and registered notifiers should fire on ECC interrupts.
- Failure signals include missing interrupts, ioremap failures, absent `cache-level`, and panic on uncorrectable directory ECC.
