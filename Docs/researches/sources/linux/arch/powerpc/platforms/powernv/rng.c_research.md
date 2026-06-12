# Research: sources/linux/arch/powerpc/platforms/powernv/rng.c

## Purpose
This file provides the PowerNV platform random-seed backend. It prefers the POWER9+ `DARN` instruction, and falls back to the older PowerNV device-tree-described hardware RNG (`ibm,power-rng`) when `DARN` is unavailable.

## Important APIs/Data Structures
- `struct pnv_rng` stores the mapped MMIO addresses and a per-device whitening mask.
- `pnv_get_random_darn()` issues `PPC_DARN(..., 1)` and rejects the architectural error value `DARN_ERR`.
- `pnv_get_random_long()` is the exported platform RNG entry point used through `ppc_md.get_random_seed`.
- `pnv_rng_init()` installs the early provider choice.
- `pnv_rng_late_init()` creates OF platform devices for discovered RNG nodes after core init.

## Control Flow
Boot starts in `pnv_rng_init()`. It first tries `initialise_darn()`, which probes `CPU_FTR_ARCH_300` and performs up to ten `DARN` attempts before wiring `ppc_md.get_random_seed` to `pnv_get_random_darn()`. If that path fails, the code checks for `ibm,power-rng` nodes and temporarily points `ppc_md.get_random_seed` at `pnv_get_random_long_early()`.

The early fallback lazily allocates and maps RNG devices once slab is available, using `cmpxchg()` so only one caller performs setup. `rng_create()` maps the MMIO resource, seeds the whitening mask from the first hardware read, associates the device with CPUs on the same chip via `rng_init_per_cpu()`, and installs `pnv_get_random_long()`.

Runtime reads call `pnv_get_random_long()`, which chooses the normal or real-mode register accessor based on `MSR_DR`, then applies `rng_whiten()` to mix the previous mask into the newly read value.

## Dependencies
- Device tree discovery through OF helpers such as `of_find_compatible_node()` and `of_address_to_resource()`.
- PowerPC platform hooks in `ppc_md`.
- CPU and chip topology helpers such as `cpu_to_chip_id()`.
- Real-mode MMIO helpers for the no-translation path.

## Integration Points
- Exports `pnv_get_random_long()` for other kernel users.
- Installs the platform random-seed callback in `ppc_md`.
- Uses `machine_subsys_initcall(powernv, pnv_rng_late_init)` so late device creation happens only on PowerNV.

## Risks
- The MMIO fallback assumes every calling CPU has a valid per-CPU `pnv_rng` pointer once installed.
- Whitening is simple parity-driven state, so failures in device assignment or stale chip mapping would silently affect output quality.
- The early setup path depends on slab becoming available before a caller needs the fallback source.

## Test/Build Signals
- Built only in the PowerNV platform code.
- The late-init path creates OF devices only when `ppc_md.get_random_seed` resolved to the MMIO implementation.
- Success is observable by `ppc_md.get_random_seed` being set to either `pnv_get_random_darn` or `pnv_get_random_long`.
