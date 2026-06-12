# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-l2t-defs.h

## Purpose
Defines the L2 tag-array error register layout for multiple Octeon chip families. The header is dedicated to ECC, lock-error, failing-address, and syndrome reporting for the cache tag path.

## Important APIs/Data Structures
- `CVMX_L2T_ERR` is the sole CSR macro.
- `union cvmx_l2t_err` is the generic layout and includes ECC enable, interrupt enable, single- and double-bit error state, failing syndrome, failing address/set information, lock-error indicators, and `fadru`.
- Model-specific layouts `cvmx_l2t_err_cn30xx`, `cn31xx`, `cn38xx`, `cn50xx`, and `cn52xx` show that field widths and reserved holes vary across SoC families.

## Control Flow
The header has no executable code. Consumers read the tag-error register when a cache tag fault or lock anomaly occurs, interpret the fields using the model-appropriate union view, and may write back interrupt-enable or ECC-enable state during initialization. The existence of many family-specific variants means model selection is part of the effective control flow even though it lives outside this file.

## Dependencies
- Includes `<uapi/asm/bitfield.h>` for `__BITFIELD_FIELD`.
- Depends on the broader Octeon model-detection machinery so callers know which union variant matches the running chip.
- Depends on external CSR access helpers.

## Integration Points
- Used by L2 fault handlers, diagnostics, and debug tooling that need to decode tag-side ECC failures.
- Pairs naturally with `cvmx-l2d-defs.h` to cover both tag and data paths of the L2 cache.

## Risks
- The model-specific field differences are the main hazard; decoding a CN52XX register with the generic or another family’s layout can yield plausible but incorrect failing-address data.
- Lock-related error bits mean this register may also surface misuse of cache-lock APIs, not only memory corruption.

## Test/Build Signals
- Build signals are mostly successful macro and union references.
- Runtime signals are meaningful ECC diagnostics, correct interrupt enable behavior, and accurate failing-address/syndrome decoding when induced or observed tag faults occur.
