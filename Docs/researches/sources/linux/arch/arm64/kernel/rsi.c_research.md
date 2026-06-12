# Research: sources/linux/arch/arm64/kernel/rsi.c

## Purpose
- Initializes and exposes arm64 Realm Services Interface (RSI) support used for RME/Realm guests.
- Sets up memory-encryption semantics, protected-memory detection, and an ioremap policy hook based on RIPAS state.

## Important APIs/Data Structures
- `static struct realm_config config`: stores firmware-provided Realm configuration.
- Exported state: `prot_ns_shared`, `rsi_present`, and `cc_platform_has()`.
- `arm64_rsi_is_protected()`: checks whether a physical range is trusted/protected by walking RSI IPA state.
- `arm64_rsi_init()`: top-level init hook that verifies conduit/version/config, registers hooks, converts memory ranges, and enables the static key.

## Control Flow
- Initialization requires SMC conduit, matching RSI ABI version, successful realm config retrieval, successful ioremap hook registration, and memory-encryption ops registration.
- Once enabled, `arm64_rsi_setup_memory()` iterates every memblock range and converts it to protected memory, panicking on failure because later accesses would become fatal SEAs.
- `realm_ioremap_hook()` chooses encrypted vs decrypted pgprot depending on whether the target range is protected.

## Dependencies
- Depends on SMCCC/PSCI environment, memblock iteration, SWIOTLB/CC platform plumbing, and arm64 memory-encryption hooks.
- Uses `asm/rsi.h` firmware-call helpers and RIPAS semantics.

## Integration Points
- Called from `setup.c` during architecture setup.
- Affects general MMIO mapping behavior and confidential-computing capability reporting for the rest of the kernel.

## Risks
- Initialization is fail-hard for memory conversion because partial setup would leave the kernel running on unusable memory.
- `arm64_rsi_is_protected()` relies on repeated firmware state queries; unexpected RIPAS behavior changes how the kernel treats physical ranges.

## Test/Build Signals
- Boot logs report negotiated RSI version and dummy platform-device registration failures.
- Presence of `rsi_present` static key and successful protected-memory setup are the main runtime indicators.

