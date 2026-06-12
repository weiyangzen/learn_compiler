# Research: sources/linux/arch/x86/kernel/cpu/mtrr/centaur.c

## Purpose
This file implements the Centaur/WinChip MCR-based MTRR backend for 32-bit legacy CPUs. It translates generic MTRR operations into `MSR_IDT_MCR*` programming and keeps a small cached copy of register state.

## Important APIs/Data Structures
- `centaur_mcr[8]`: cached high/low register pairs.
- `centaur_mcr_reserved` and `centaur_mcr_type`: local backend policy state.
- `centaur_get_free_region()`, `centaur_get_mcr()`, `centaur_set_mcr()`, `centaur_validate_add_page()`: backend operations.
- `const struct mtrr_ops centaur_mtrr_ops`: interface consumed by the common layer.

## Control Flow
Once selected by `legacy.c`, the generic MTRR core routes add/delete/get requests through these callbacks. `centaur_get_free_region()` scans for an unused slot while respecting reserved bits; `centaur_set_mcr()` converts type/size/base to the vendor-specific encoding and writes the corresponding MCR MSR.

## Dependencies
- Uses `mtrr.h`, `asm/mtrr.h`, `asm/msr.h`, and shared helpers like `positive_have_wrcomb()`.

## Integration Points
- Selected by `mtrr_set_if()` when `X86_FEATURE_CENTAUR_MCR` is present.
- Operates entirely behind the `mtrr_if` abstraction used by `mtrr.c` and `if.c`.

## Risks
- Behavior depends on `centaur_mcr_type`, which changes the interpretation of low bits; incorrect initialization elsewhere would alter effective cache type mapping.
- Validation intentionally supports only WC and, on some variants, UC. Unsupported-type callers fail.
- Local cached register state must remain consistent with hardware writes.

## Test/Build Signals
- Build signal: compiled only for 32-bit legacy support.
- Runtime signal: invalid type requests emit warnings about supported cache modes.
- Structural signal: backend advertises eight variable registers and positive WC support through `centaur_mtrr_ops`.
