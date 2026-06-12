# Research: sources/linux/include/linux/random.h

## Purpose
This header exposes the kernel random number generator interface: entropy injection, random byte/integer retrieval, bounded uniform helpers, RNG initialization, and random device file operations.

## Important APIs/data structures
Entropy APIs include `add_device_randomness`, `add_bootloader_randomness`, `add_input_randomness`, `add_interrupt_randomness`, `add_hwgenerator_randomness`, and VM fork notifier helpers under `CONFIG_VMGENID`. Retrieval APIs include `get_random_bytes`, fixed-width integer helpers, `get_random_long`, `get_random_u32_below`, `get_random_u32_above`, `get_random_u32_inclusive`, and `get_random_bytes_wait`. Initialization/status APIs include `random_init_early`, `random_init`, `rng_is_initialized`, `wait_for_random_bytes`, and `execute_with_initialized_rng`.

## Control flow
Boot code seeds early entropy, device/input/interrupt/hardware paths mix additional randomness, and consumers fetch bytes or integers. Bounded helper flow uses compile-time optimized reciprocal multiplication for constant ceilings and delegates to `__get_random_u32_below()` for variable ceilings. Wait helpers block until the RNG is initialized before fetching bytes.

## Dependencies
It includes bug, kernel, list, and UAPI random definitions. It relies on build options such as `CONFIG_VMGENID`, `CONFIG_SMP`, and `MODULE`.

## Integration points
The header is used by security-sensitive kernel consumers, device drivers, networking, filesystems, `/dev/random` and `/dev/urandom`, CPU hotplug RNG preparation, VM generation ID notifications, and latent entropy plugin support.

## Risks
`get_random_u32_below()` requires a positive ceiling; constant invalid input triggers build-time checks, but variable invalid input must be avoided by callers. Entropy injection APIs do not all credit entropy equally, so callers must use the right source-specific function.

## Test/build signals
Signals include RNG boot initialization, blocking behavior of `wait_for_random_bytes()`, statistical bounds tests for bounded helpers, VM fork notifier coverage, SMP CPU hotplug hooks, and random/urandom device availability in non-module builds.
