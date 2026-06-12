# Research: sources/linux/drivers/crypto/amcc/crypto4xx_core.c

## Purpose
This is the operational center of the PPC4xx crypto accelerator driver. It initializes hardware, allocates descriptor rings and shadow SA/state pools, builds packet descriptors from Crypto API requests, handles ISR/tasklet completion, registers algorithms, exposes a simple PRNG, and coordinates optional TRNG probing.

## Important APIs/Data Structures
- Ring and pool builders: `crypto4xx_build_pdr()`, `crypto4xx_build_gdr()`, `crypto4xx_build_sdr()`.
- Descriptor submission path: `crypto4xx_build_pd()`.
- Completion path: `crypto4xx_bh_tasklet_cb()`, `crypto4xx_pd_done()`, `crypto4xx_cipher_done()`, and `crypto4xx_aead_done()`.
- Algorithm registry: `static struct crypto4xx_alg_common crypto4xx_alg[]`.
- Device lifecycle: `crypto4xx_probe()` / `crypto4xx_remove()`.

## Control Flow
Probe resets the SoC crypto block through DCR registers, allocates the core/device objects, sizes and initializes descriptor rings, maps MMIO, requests the IRQ, initializes hardware registers with `crypto4xx_hw_init()`, registers all skcipher/AEAD/RNG algorithms, and finally probes optional TRNG support. Runtime requests enter through algorithm callbacks in `crypto4xx_alg.c`, which call `crypto4xx_build_pd()`. That function reserves gather/scatter/packet descriptors under a spinlock, copies or maps source/destination SGs, writes a shadow SA and state record pointer into the packet descriptor, marks the packet ready, and pokes the engine. The IRQ top half clears status and schedules a tasklet; the tasklet drains completed packet descriptors from the tail, copies output back when scatter buffers were used, updates IV/auth tags, completes the original async request, and returns ring ownership.

## Dependencies
Uses platform bus, OF resource helpers, DCR reset registers, tasklets, DMA-coherent memory, Linux Crypto API registration, scatterwalk, and the SA/register definitions in the companion headers. Optional TRNG integration comes through `crypto4xx_trng.h`.

## Integration Points
- Central service for `crypto4xx_alg.c`, which delegates all hardware submission to `crypto4xx_build_pd()`.
- Consumes descriptor and SA layouts from `crypto4xx_reg_def.h` and `crypto4xx_sa.h`.
- Exposes an RNG algorithm (`crypto4xx_rng`) and separately calls the optional hwrng probe.

## Risks
Descriptor-ring ownership is the main complexity: gather, scatter, and packet reservations must stay consistent under contention and rollback paths. The driver uses a tasklet for completion, so changes to locking or memory barriers can create use-after-free or stale-descriptor bugs. AEAD completion both copies payloads and verifies/attaches ICVs, making it a correctness hotspot. The hardware backlog policy is intentionally asymmetric for backlogged and non-backlogged callers, so queue-depth logic is semantically significant.

## Test/Build Signals
This file defines most runtime signals: probe/reset success, IRQ handling, algorithm registration, and packet completion. Build-time validation includes successful linkage of all algorithms in `crypto4xx_alg[]` and the optional TRNG stubs/implementation. Runtime testing should include ring-pressure scenarios, mixed AEAD/skcipher workloads, and error-path checks such as `-EAGAIN`, `-EBUSY`, and AEAD authentication failure propagation.
