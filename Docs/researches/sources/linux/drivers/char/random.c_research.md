# Research: sources/linux/drivers/char/random.c

## Purpose
Implements the kernel RNG: entropy collection, ChaCha-based CRNG expansion, exported in-kernel random APIs, `/dev/random` and `/dev/urandom`, `getrandom(2)`, readiness waiting, and the `/proc/sys/kernel/random` sysctl surface.

## Important APIs/Data Structures
- Readiness and exported wait helpers: `rng_is_initialized()`, `wait_for_random_bytes()`, `execute_with_initialized_rng()`.
- CRNG state:
  - `base_crng`: globally reseeded ChaCha key and generation.
  - per-CPU `crngs`: fast-path key-erasure state.
- Entropy pool:
  - `input_pool.hash`: BLAKE2s-based accumulator.
  - `input_pool.init_bits`: tracked credited entropy toward `CRNG_EARLY` / `CRNG_READY`.
- Extraction and mixing: `mix_pool_bytes()`, `extract_entropy()`, `crng_reseed()`, `crng_make_state()`.
- Entropy inputs: `add_device_randomness()`, `add_hwgenerator_randomness()`, `add_bootloader_randomness()`, `add_vmfork_randomness()`, `add_interrupt_randomness()`, `add_input_randomness()`, `add_disk_randomness()`.
- Userspace interfaces: `getrandom` syscall, `random_fops`, `urandom_fops`, `random_ioctl()`.

## Control Flow
- Early boot seeds the input pool with architecture randomness, command line, bootloader seeds, and timers (`random_init_early()`, `random_init()`).
- Before readiness, entropy is accumulated into `input_pool` and credited through `_credit_init_bits()`. Crossing `POOL_EARLY_BITS` seeds the early base CRNG; crossing `POOL_READY_BITS` forces a reseed, flips readiness state, wakes waiters, and notifies async listeners.
- Consumers call `get_random_bytes()` or the syscall/device interfaces, which derive output through `crng_make_state()` and fast key erasure.
- Reseeding updates `base_crng`, bumps generation counters, and invalidates per-CPU derived state lazily.
- `/dev/random` blocks on readiness; `/dev/urandom` does not and emits rate-limited warnings when uninitialized reads occur.
- Sysctls expose pool size, available entropy accounting, boot UUID, and legacy knobs whose writes no longer change behavior.

## Dependencies
- Depends on crypto primitives (`crypto/chacha.h`, `crypto/blake2s.h`), architecture randomness hooks, per-CPU and workqueue infrastructure, timers, notifier chains, suspend notifications, vDSO RNG data, and syscall/VFS plumbing.
- Disk entropy integration is conditional on `CONFIG_BLOCK`; VM fork handling depends on `CONFIG_VMGENID`; sysctl support depends on `CONFIG_SYSCTL`.

## Integration Points
- Exports the core in-kernel random APIs used throughout the kernel.
- Supplies `random_fops` and `urandom_fops`, which `mem.c` publishes on minors 8 and 9.
- Connects to PM notifications, CPU hotplug, input events, block I/O timing, bootloader seed paths, hardware RNG drivers, and vDSO getrandom support.

## Risks
- This file is security-critical; mistakes in readiness accounting, reseed sequencing, or extraction would affect the whole system's cryptographic strength.
- The distinction between credited entropy and uncredited mixing is deliberate; changing it carelessly could cause overestimation of entropy.
- Multiple early-boot and per-CPU fast paths rely on subtle locking and generation rules; races here are hard to test exhaustively.

## Test/Build Signals
- `device_initcall(random_sysctls_init)` registers sysctls; major interfaces are built into core kernel behavior rather than a loadable driver.
- Numerous exported symbols indicate broad kernel dependency.
- Configuration materially changes code paths (`CONFIG_SMP`, `CONFIG_BLOCK`, `CONFIG_SYSCTL`, `CONFIG_VDSO_GETRANDOM`, VMGENID, suspend options).
- No dedicated tests are in this file; operational signals are readiness notifications (`"crng init done"`), warning rate limits, and subsystem-wide consumers.
