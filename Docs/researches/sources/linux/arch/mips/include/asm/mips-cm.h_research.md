# Research: sources/linux/arch/mips/include/asm/mips-cm.h

## Purpose
This header defines the Coherence Manager (CM) interface for CPS-class MIPS systems. It exposes probe/presence helpers, base-address discovery hooks, register accessor generators, and a large register/bitfield map for global and core-scoped CM control blocks.

## Important APIs/data structures
- External state: `mips_gcr_base`, `mips_cm_l2sync_base`, `mips_cm_is64`, `mips_cm_is_l2_hci_broken`.
- Discovery APIs: `mips_cm_phys_base()`, `mips_cm_l2sync_phys_base()`, `mips_cm_probe()`, `mips_cm_present()`, `mips_cm_update_property()`, `mips_cm_has_l2sync()`, `mips_cm_error_report()`.
- Register accessor generator macros: `GCR_ACCESSOR_RO/RW`, `GCR_CX_ACCESSOR_RO/RW`.
- Register families such as `config`, `base`, `rev`, `error_mask`, `gic_base`, `cpc_base`, `reg{0..3}_base`, `reg{0..3}_mask`, `l2_config`, `l2_ram_config`, `l2sm_cop`.
- Revision constants `CM_REV_CM2`, `CM_REV_CM2_5`, `CM_REV_CM3`, `CM_REV_CM3_5`.

## Control flow
1. Early boot probes the CM via `mips_cm_probe()` and establishes `mips_gcr_base`.
2. Callers test `mips_cm_present()` before touching CM state.
3. Accessor macros synthesize `read_gcr_*`, `write_gcr_*`, and related helpers that perform raw 32-bit or 64-bit MMIO based on `mips_cm_is64`.
4. Higher-level code programs GIC/CPC bases, address regions, error handling, and L2 features through those accessors.

## Dependencies
- Must be included via `asm/mips-cps.h`, enforced by a preprocessor error.
- Includes `bitfield.h`, `bitops.h`, and `errno.h`.
- Depends on `CPS_ACCESSOR_*` macros from `mips-cps.h`.

## Integration points
- Central dependency for CPS cluster/cluster-power/GIC code.
- Bridges device-tree properties into CM runtime state via `mips_cm_update_property()`.
- Supplies base addresses and capability checks used by interrupt, cache, and SMP subsystems.

## Risks
- The interface mixes compile-time register definitions with runtime width selection; incorrect `mips_cm_is64` handling would corrupt every 64-bit register access.
- Raw register programming is highly hardware-specific and must be serialized correctly across cores when using redirect blocks.
- Broken-HCI handling is exposed as a flag, meaning callers must actively respect it.

## Test/build signals
- Build signal is correct inclusion through `mips-cps.h` and successful generation of accessor inlines.
- Runtime signals include successful CM probe, correct revision reporting, sane GIC/CPC base discovery, and stable coherence/L2 behavior.
