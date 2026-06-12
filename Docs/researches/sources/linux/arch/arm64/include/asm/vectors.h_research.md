# Research: sources/linux/arch/arm64/include/asm/vectors.h

## Purpose
- Declares exception vector symbols and the selector logic for branch-history hardening and KPTI trampoline vectors.

## Important APIs/data structures
- Exports vector array symbols such as `vectors`, `tramp_vectors`, and `__bp_harden_el1_vectors`.
- `enum arm64_bp_harden_el1_vectors` defines the slot numbering that must match arrays in `entry.S`.
- `arm64_get_bp_hardening_vector()` returns either trampoline virtual aliases or the in-image hardening vector address.

## Control flow
- At runtime the selector checks whether the CPU uses the KPTI trampoline mapping; if so it computes a trampoline alias, otherwise it indexes the in-kernel hardening vector block.
- When branch-history mitigation is disabled, the mitigation enum entries collapse to `-1` and only the KPTI vector path remains meaningful.

## Dependencies
- Depends on percpu support, bug checks, fixmap definitions, and cpucap queries such as `ARM64_UNMAP_KERNEL_AT_EL0`.

## Integration points
- Tied directly to low-level entry code and speculation mitigations; the comment explicitly documents ordering constraints against `entry.S` tables.

## Risks
- Enum reordering or alias math errors would misroute exceptions into the wrong vector page.
- The function warns if callers ask for the KPTI slot when trampoline support is unavailable, indicating a strong assumption about call sites.

## Test/build signals
- Build behavior changes with `CONFIG_MITIGATE_SPECTRE_BRANCH_HISTORY` and `CONFIG_UNMAP_KERNEL_AT_EL0`.
