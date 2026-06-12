# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_defs.h

## Purpose
This header is the foundational definitions layer for the SiByte header family. It defines the chip/pass feature-mask system, the naming conventions used throughout the register headers, the primitive bitfield-construction macros, and the low-level CSR access helpers.

## Important APIs/Data Structures
The most important interfaces are:
- Feature-mask constants such as `SIBYTE_HDR_FMASK_1250_*`, `SIBYTE_HDR_FMASK_112x_*`, and `SIBYTE_HDR_FMASK_1480_*`.
- Feature predicates: `SIBYTE_HDR_FEATURE_CHIP`, `SIBYTE_HDR_FEATURE`, `SIBYTE_HDR_FEATURE_EXACT`, `SIBYTE_HDR_FEATURE_UP_TO`, and the derived `SIBYTE_HDR_FEATURE_1250_112x`.
- Integer and bitfield helpers: `_SB_MAKE64`, `_SB_MAKE32`, `_SB_MAKEMASK1`, `_SB_MAKEMASK`, `_SB_MAKEVALUE`, `_SB_GETVALUE`, and their 32-bit forms.
- CSR access macros: `SBWRITECSR(csr, val)` and `SBREADCSR(csr)`.

The file also documents the standard SiByte prefix taxonomy (`A_`, `R_`, `S_`, `M_`, `V_`, `G_`, `K_`), which is effectively a naming contract for every dependent header.

## Control Flow
This file is almost entirely compile-time logic:
1. It validates that the compiler environment is at least ANSI C89-compatible.
2. It chooses a default feature mask when `SIBYTE_HDR_FEATURES` is not defined.
3. It switches helper implementations between C and assembler contexts.
4. It enables CSR accessors only for `__mips64` non-assembler builds.

All later SiByte headers depend on these compile-time branches to expose the right macro set for the selected chip family and revision.

## Dependencies
The file has no direct includes, but it assumes several external definitions exist in the including environment:
- `uint32_t` and `uint64_t`
- `PHYS_TO_K1`
- `__mips64`, `__ASSEMBLER__`, and normal compiler predefined macros

This makes it intentionally low-level and widely reusable, but also somewhat brittle if included outside the expected environment.

## Integration Points
Every listed source header depends on this file either directly or transitively. Integration points include:
- Feature gating of per-pass register fields.
- Shared bitfield encoding/decoding for all register content headers.
- CSR reads/writes by low-level platform code.

Without this header, the other SiByte headers lose both their vocabulary and their revision-selection mechanism.

## Risks
- The feature-gating API is token-sensitive. The comments explicitly warn that chip/pass names must match the macro namespace exactly.
- The helper macros are raw shift/mask operations with no overflow or width validation.
- CSR accessors appear only in some build modes, so consumers that assume they always exist can fail unexpectedly.
- The file relies on external types and address macros rather than defining them itself.

## Test/Build Signals
The strongest signals are broad compile success across:
- C and assembler translation units.
- Different `SIBYTE_HDR_FEATURES` selections.
- 32-bit versus 64-bit helper use sites.

Because all downstream headers depend on this one, breakage here usually appears as widespread macro failures, missing feature-gated symbols, or incorrect CSR access typing.
