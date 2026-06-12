# Research: sources/linux/drivers/crypto/tegra/tegra-se-main.c

## Purpose
Provides the Tegra Security Engine driver’s platform and host1x integration: command buffer allocation, host1x job submission, crypto engine startup, algorithm registration hooks, and module probe/remove plumbing for Tegra234 AES and hash SE instances.

## Important APIs/Data Structures
- `struct tegra_se_cmdbuf` and the `host1x_bo_ops` implementation (`tegra_se_cmdbuf_get/put/pin/unpin/mmap`): adapt coherent DMA command buffers into host1x buffer objects.
- `tegra_se_host1x_bo_alloc()`: allocates 4 KiB coherent command/key buffers used by algorithm workers.
- `tegra_se_host1x_submit()`: allocates a host1x job, attaches one gather, pins it, submits it, waits on the syncpoint, and reports timeout or submission failures.
- `tegra_se_client_init()` / `tegra_se_client_deinit()`: request the host1x channel and syncpoint, allocate command buffers, and invoke per-hardware algorithm registration/de-registration callbacks.
- `tegra_se_probe()` / `tegra_se_remove()`: platform-driver hooks that map registers, enable clocks, fetch the IOMMU stream ID, start the crypto engine, and register/unregister the host1x client.
- Hardware descriptors `tegra234_aes_hw` and `tegra234_hash_hw`: bind register banks, host1x class IDs, and algorithm init/deinit functions for the two compatible strings.

## Control Flow
- Module init registers both a `host1x_driver` and a `platform_driver`; runtime matching is driven by the OF table for `nvidia,tegra234-se-aes` and `nvidia,tegra234-se-hash`.
- `tegra_se_probe()` allocates `struct tegra_se`, stores match data, maps the MMIO region, enables the clock, obtains the IOMMU stream ID, writes it to `SE_STREAM_ID`, starts a generic `crypto_engine`, and registers the host1x client.
- Host1x later calls `tegra_se_client_init()`, which requests a channel and syncpoint, allocates `cmdbuf` and `keybuf`, and finally calls either `tegra_init_aes()` or `tegra_init_hash()` based on the matched hardware descriptor.
- Algorithm workers in the sibling source files submit host1x command streams through `tegra_se_host1x_submit()`, which blocks until the syncpoint advances or times out.
- Teardown runs in reverse: `tegra_se_remove()` stops the crypto engine and unregisters the host1x client; `tegra_se_client_deinit()` unregisters algorithms and frees host1x/channel resources.

## Dependencies
- Host1x framework types and job APIs.
- Linux platform driver, DMA API, clock API, IOMMU stream-ID helper, and crypto engine framework.
- Shared Tegra SE declarations in `tegra-se.h`.
- Algorithm initialization functions implemented in `tegra-se-aes.c` and `tegra-se-hash.c`.

## Integration Points
- Bridges the platform device to host1x, which is the actual submission path used by all crypto operations.
- Supplies `struct tegra_se` instances consumed by algorithm-specific code, including `dev`, `base`, `engine`, `syncpt`, `cmdbuf`, `keybuf`, and hardware register descriptions.
- Uses OF match data to split AES and hash engines into separate hardware-class instances while reusing one common infrastructure file.

## Risks
- `tegra_se_host1x_submit()` is synchronous and waits indefinitely up to `MAX_SCHEDULE_TIMEOUT`; host1x stalls therefore translate directly into hung crypto requests.
- Error cleanup needs to unwind channel, syncpoint, and buffer allocation in the right order; mistakes here leak DMA memory or leave host1x objects alive.
- `tegra_se_client_deinit()` releases `cmdbuf` but not `keybuf` explicitly in the shown code path, which merits scrutiny because `keybuf` is allocated separately during init.

## Test/Build Signals
- Build signals include host1x API compatibility and presence of Tegra-specific helpers like `tegra_dev_iommu_get_stream_id`.
- Probe-time signals are strong: failures to enable the clock, get the stream ID, request a host1x channel, or register algorithms all emit explicit error logs.
- Runtime signals come from successful host1x job submission and algorithm registration for the matched AES or hash engine.
