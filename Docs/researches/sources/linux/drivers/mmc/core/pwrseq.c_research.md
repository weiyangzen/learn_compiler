# Research: sources/linux/drivers/mmc/core/pwrseq.c

## Purpose
`pwrseq.c` implements the MMC power-sequence registry and dispatch layer for device-tree-described power sequencing providers. It lets host controllers reference a provider through the `mmc-pwrseq` phandle and then call common pre-power, post-power, power-off, and reset hooks.

## Important APIs and Data Structures
- `static LIST_HEAD(pwrseq_list)` stores registered providers.
- `static DEFINE_MUTEX(pwrseq_list_mutex)` serializes registry lookups and mutations.
- Public functions include `mmc_pwrseq_alloc()`, `mmc_pwrseq_free()`, lifecycle hook dispatchers, `mmc_pwrseq_register()`, and `mmc_pwrseq_unregister()`.
- Providers are described by `struct mmc_pwrseq` and `struct mmc_pwrseq_ops` from `pwrseq.h`.

## Control Flow
- `mmc_pwrseq_alloc()` parses the host parent's `mmc-pwrseq` phandle, scans registered providers for a matching OF node, tries to acquire the provider module, and stores it in `host->pwrseq`; no phandle is not an error, but an unmatched phandle returns `-EPROBE_DEFER`.
- Hook functions load `host->pwrseq` and call the matching callback only when present.
- `mmc_pwrseq_free()` drops the provider module reference and clears the host pointer.
- Register and unregister add/remove providers from the global list under the mutex.

## Dependencies
- Requires `CONFIG_OF` for the non-stub implementation through `pwrseq.h`.
- Uses device tree phandles, OF node matching, Linux module reference counting, list APIs, and `struct mmc_host`.

## Integration Points
- Host allocation and power-management code call `mmc_pwrseq_alloc/free()` and hook dispatchers.
- Provider drivers in `pwrseq_emmc.c`, `pwrseq_sd8787.c`, and `pwrseq_simple.c` register their `struct mmc_pwrseq`.
- `mmc.c` uses `mmc_pwrseq_reset()` during fallback hardware reset recovery.

## Risks
- Missing providers correctly defer probing; changing that behavior can make hosts probe before reset/GPIO/clock sequencing is available.
- Module reference acquisition failure logs an error but leaves matching logic to continue; improper module lifetime handling could leave dangling provider callbacks.
- Registry matching depends on provider device OF nodes matching the phandle target.

## Test and Build Signals
- Build depends on OF and module APIs when `CONFIG_OF` is enabled; otherwise inline stubs are used from the header.
- Runtime signal is "allocated mmc-pwrseq" on hosts whose device tree supplies a valid `mmc-pwrseq`.
- Provider probe ordering can be validated by observing `-EPROBE_DEFER` before provider registration and success afterward.
