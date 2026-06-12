# Research: sources/linux/drivers/cache/hisi_soc_hha.c

## Purpose
This driver exposes cache-maintenance capability from the HiSilicon Hydra Home Agent (HHA) to the generic cache-coherency framework, mainly for memory-hotplug-style workflows that need systemwide clean+invalidate over physical ranges.

## Important APIs/Data Structures
- `struct hisi_soc_hha`: embeds `struct cache_coherency_ops_inst`, a mutex, and the mapped HHA register base.
- Cache-coherency callbacks: `hisi_soc_hha_wbinv()` and `hisi_soc_hha_done()`.
- Poll helper: `hisi_hha_cache_maintain_wait_finished()`.
- Registration object: `hha_ops`.
- Driver entry points: `hisi_soc_hha_probe()` and `hisi_soc_hha_remove()`.

## Control Flow
- Probe allocates a cache-coherency ops instance, initializes the mutex, maps the HHA MMIO region, and registers the instance with the cache-coherency core.
- `hisi_soc_hha_wbinv()` validates the request, aligns the address range to the hardware’s 128-byte maintenance granularity, waits for the previous command to finish, programs start/length registers, and triggers a clean-invalidate range operation.
- `hisi_soc_hha_done()` is the completion fence used by the framework to wait until the controller clears the enable bit.
- Remove unregisters the instance, unmaps MMIO, and releases the ops reference.

## Dependencies
- Generic cache-coherency framework (`linux/cache_coherency.h`).
- Platform-device core and ACPI matching (`HISI0511`).
- MMIO polling via `readl_poll_timeout_atomic()`.

## Integration Points
- Other kernel code uses the generic cache-coherency framework, not HHA-specific entry points; this driver plugs into that framework through `cache_coherency_ops_instance_register()`.
- ACPI namespace must describe the HHA device and MMIO resource.
- Systems with multiple HHAs can register multiple instances; hardware itself decides whether a given instance owns the requested range.

## Risks
- The hardware ownership model is unusual: the driver intentionally submits unfiltered ranges and trusts the HHA to no-op if it is not responsible.
- Requests serialize per HHA instance under a mutex, so overlapping or long-running maintenance operations can block each other.
- `wbinv()` only launches work; callers must also respect the `done()` fence semantics or they may assume completion too early.

## Test/Build Signals
- Build signal: module/platform driver selected by `CONFIG_HISI_SOC_HHA` and importing namespace `CACHE_COHERENCY`.
- Probe signal: successful MMIO map and ops registration indicate the instance is live.
- Runtime signal: framework users should observe successful clean+invalidate completion instead of `-EBUSY`/`-ETIMEDOUT`.
- Failure signals include invalid zero-length requests and timeout waiting for the enable bit to clear.
