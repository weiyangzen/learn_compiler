# Research: sources/linux/drivers/crypto/allwinner/sun8i-ss/sun8i-ss-core.c

## Purpose
Acts as the top-level platform driver for the Allwinner A80/A83T SecuritySystem block. It declares variant capability tables, exposes the static algorithm registry, owns flow allocation and power management, and provides the low-level register programming loop used by cipher operations.

## Important APIs/Data Structures
- `struct ss_variant`: variant matrix for cipher/hash capabilities, block modes, and clock names.
- `sun8i_ss_run_task()`: register-driven execution path for cipher requests, iterating over request SG entries and programming key/IV/src/dst/len registers per chunk.
- `struct sun8i_ss_alg_template ss_algs[]`: skcipher, optional RNG, and optional hash registrations.
- `allocate_flows()`: allocates per-flow crypto engines and scratch buffers for IVs, hash padding, and hash results.
- `sun8i_ss_probe()` / `sun8i_ss_remove()`: platform lifetime.

## Control Flow
Probe allocates the device object, chooses a variant from OF data, maps registers, fetches clocks/reset, allocates flows and scratch buffers, sets up runtime PM, requests the shared IRQ, and registers each supported algorithm after checking the variant tables. `sun8i_ss_run_task()` is the main runtime primitive for cipher requests: it derives the control word from mode, method, direction, key length, and flow, then iterates each populated destination descriptor, programs registers, starts the engine, and waits for completion. Remove unregisters algorithms, removes debugfs state, frees flows, and disables runtime PM.

## Dependencies
Relies on the Linux Crypto Engine framework, runtime PM, clock/reset APIs, DMA-capable allocations for scratch buffers, and the shared register/struct definitions in `sun8i-ss.h`. Optional hash and PRNG support are gated by Kconfig and the Makefile.

## Integration Points
- Provides the flow engines consumed by `sun8i_ss_handle_cipher_request()` and `sun8i_ss_hash_run()`.
- Screens algorithm registration against `ss_variant` capability tables so A80 omits unsupported hashes.
- Exposes runtime stats through debugfs when enabled.

## Risks
The runtime primitive is register-driven rather than descriptor-driven, so it is sensitive to correct per-SG iteration and IV management done by callers. Interrupt enablement is performed during resume and again in hash execution, so edits around PM or IRQ setup can create hard-to-debug hangs. Flow scratch buffers are multi-purpose and shared by all requests on a lane, so serialization assumptions must hold.

## Test/Build Signals
Build-time feature signals come from the conditional algorithm table entries and the Makefile object selection. Probe logs and die ID reads are basic bring-up signals. Debugfs reports flow request counts and per-algorithm fallback counts, which are useful for confirming whether variant filtering and hardware paths are active.
