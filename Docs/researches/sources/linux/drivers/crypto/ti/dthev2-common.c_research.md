# Research: sources/linux/drivers/crypto/ti/dthev2-common.c

## Purpose
Provides the platform-driver shell for the TI DTHEv2 accelerator. It discovers hardware resources, acquires DMA channels, creates the shared crypto engine, maintains a device list, and delegates algorithm registration to subsystem-specific code.

## Important APIs/data structures
- `struct dthe_list dthe_dev_list`: global round-robin list of active DTHE devices.
- `dthe_get_dev()`: resolves a device for transform contexts and rotates the list for simple load spreading.
- `dthe_copy_sg()`: helper to mirror a portion of one scatterlist into another.
- `dthe_dma_init()`: acquires and configures `rx`, `tx1`, and `tx2` DMA channels.
- `dthe_probe()` / `dthe_remove()`: platform lifecycle.

## Control flow
Probe allocates `struct dthe_data`, maps MMIO registers, adds the instance to the global device list, initializes DMA channels, allocates a one-request crypto engine, starts it, and registers algorithms through `dthe_register_algs()`. Removal reverses that sequence by unlinking the device, unregistering algorithms, shutting down the crypto engine, and releasing DMA channels. Helper calls from transform setup use `dthe_get_dev()` to bind transforms lazily to an available device.

## Dependencies
- Platform bus and OF match table (`ti,am62l-dthev2`).
- DMAEngine slave-channel API.
- Linux crypto engine core.
- Algorithm registration exported by `dthev2-aes.c`.

## Integration points
- Owns the shared `struct dthe_data` consumed by AES transform contexts.
- Exposes module entry through `module_platform_driver(dthe_driver)`.
- Supplies common helpers declared in `dthev2-common.h`.

## Risks
- `dthe_get_dev()` assumes the device list is non-empty and uses `list_first_entry()`, so callers rely on transforms only existing after successful probe.
- Algorithm registration is global while devices are stored in a list; multi-device semantics are simple rather than topology-aware.
- Probe failure unwinding must keep DMA, engine, and list state synchronized.

## Test/build signals
- Build signal is successful compilation as part of the TI DTHEv2 module.
- Runtime signal is probe success, DMA channel acquisition, crypto-engine start, and subsequent algorithm registration.
- No file-local tests are present; platform bring-up logs are the main validation surface.
