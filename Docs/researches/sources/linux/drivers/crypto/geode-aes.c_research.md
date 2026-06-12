# Research: sources/linux/drivers/crypto/geode-aes.c

## Purpose
This file implements the AMD Geode LX hardware AES driver. It exposes both the legacy single-block `cipher` API and modern `skcipher` ECB/CBC APIs, drives the PCI/MMIO hardware engine for 128-bit AES keys, and falls back to software implementations for 192-bit and 256-bit keys that the hardware cannot process directly.

## Important APIs/Data Structures
- Global hardware state: `_iobase` MMIO pointer and `lock` spinlock serialize access to the single hardware engine.
- MMIO helpers `_writefield()` and `_readfield()` write/read 128-bit key or IV registers.
- `do_crypt()`: programs physical source/destination addresses and length, starts the engine, polls for completion, and clears the interrupt status.
- `geode_aes_crypt()`: top-level hardware block/CBC helper that loads IV and key, invokes `do_crypt()`, and updates CBC IV state.
- Setkey functions `geode_setkey_cip()` and `geode_setkey_skcipher()` choose hardware vs software fallback based on key size.
- Fallback management: `fallback_init_cip()`, `fallback_exit_cip()`, `geode_init_skcipher()`, and `geode_exit_skcipher()`.
- Skcipher execution path `geode_skcipher_crypt()` plus ECB/CBC wrappers.
- PCI lifecycle hooks `geode_aes_probe()` and `geode_aes_remove()`.
- Algorithm registrations: `geode_alg` for `aes`, and `geode_skcipher_algs[]` for `cbc(aes)` and `ecb(aes)`.

## Control Flow
- PCI probe enables the device, requests BARs, maps MMIO, clears pending interrupt state, registers the block cipher algorithm, then registers the skcipher algorithms.
- Transform init allocates matching fallback algorithms. The skcipher path also enlarges request size to embed a fallback request.
- Setkey stores the key locally if it is 128 bits. For 192/256-bit keys, the driver sets flags on the fallback transform and delegates setkey to software instead.
- Cipher/skcipher operations check `keylen`. If not 128-bit, they route directly to the fallback cipher/skcipher.
- Hardware skcipher requests walk the source/destination scatterlists with `skcipher_walk_virt()`, invoke `geode_aes_crypt()` on block-aligned chunks, and preserve the IV for CBC mode.
- Remove unregisters algorithms and tears down PCI/MMIO resources.

## Dependencies
- Uses PCI APIs, MMIO, polling/delay helpers, and Linux crypto cipher/skcipher internals.
- Depends on register definitions and context layout from `geode-aes.h`.
- Uses `virt_to_phys()` and therefore assumes memory passed to hardware is directly addressable in the expected way.

## Integration Points
- Exposes three Linux crypto algorithm frontends: `aes`, `cbc(aes)`, and `ecb(aes)`.
- Uses software fallback transforms as part of normal supported behavior for non-128-bit keys.
- The driver is PCI-bound and tied specifically to `PCI_DEVICE_ID_AMD_LX_AES`.

## Risks
- The hardware path assumes physically contiguous, directly translatable buffers via `virt_to_phys()`, which is a strong legacy assumption compared with modern DMA mapping practice.
- A single global spinlock serializes all hardware use, so concurrency scales poorly and incorrect lock handling would corrupt shared key/IV registers.
- `BUG_ON(ret)` in `geode_aes_crypt()` turns hardware timeout into a kernel crash rather than graceful error handling.
- Only 128-bit AES keys are truly offloaded; larger keys incur software fallback despite successful algorithm registration.

## Test/Build Signals
- Build signal: requires PCI, cipher/skcipher internals, and the Geode AES register header.
- Runtime signal: probe logs either engine enablement or initialization failure; algorithm registration failures unwind resources explicitly.
- There are no local self-tests; health is reflected in successful probe, correct crypto results, and absence of timeout-triggered BUGs.
