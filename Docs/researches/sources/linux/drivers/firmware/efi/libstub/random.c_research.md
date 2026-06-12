# Research: sources/linux/drivers/firmware/efi/libstub/random.c

## Purpose

This file obtains firmware entropy for the EFI stub and publishes a Linux random-seed configuration table. It supports both transient EFI RNG output and an optional nonvolatile `RandomSeed` EFI variable.

## Important APIs/Data Structures

- `union efi_rng_protocol` models `EFI_RNG_PROTOCOL` including mixed-mode function pointers.
- `efi_get_random_bytes()` locates the RNG protocol and calls `get_rng()`.
- `efi_random_get_seed()` builds a `struct linux_efi_random_seed`, concatenating fresh RNG bytes, EFI variable bytes, and any prior bootloader-provided seed.
- It installs `LINUX_EFI_RANDOM_SEED_TABLE_GUID` and wipes/free old seeds when replaced.

## Control Flow

Seed setup locates RNG, probes the `RandomSeed` variable size, checks for an existing config-table seed, allocates reclaim memory for all available sources, reads raw RNG or fallback RNG bytes, reads and deletes the EFI variable, appends prior seed data, records the final size, and installs the config table. Failure paths zero sensitive buffers before freeing when possible.

## Dependencies

It depends on EFI RNG protocol, EFI variable get/set wrappers, config-table lookup/installation, EFI pool allocation, and `memzero_explicit()`.

## Integration Points

Common stubs call `efi_random_get_seed()` so the kernel can initialize its PRNG with firmware-provided entropy. KASLR code calls `efi_get_random_bytes()` directly for placement seeds. The `RandomSeed` variable provides a handoff between boot stages or reboots.

## Risks

Entropy availability is firmware-dependent; failures degrade KASLR and random seeding but should not prevent boot unless a caller treats it as fatal. Deleting nonvolatile seed data is best-effort and may not physically erase storage. Existing seed size is capped defensively to avoid corrupted table abuse.

## Test/Build Signals

Runtime signals include random-seed config table presence, KASLR seed availability, and warnings when RNG or seed acquisition fails. Tests should cover no RNG, raw algorithm unsupported, existing seed table, `RandomSeed` variable success/failure, and kexec seed replacement.
