# Research: sources/libunwind/src/ppc64/Gregs.c

## Purpose
Implements PPC64 cursor register access over stored DWARF locations. It handles scalar, floating-point, and vector register classes plus special cases for IP and SP.

## Important APIs/Data Structures
Important APIs are `tdep_access_reg()` and `tdep_access_fpreg()`. Key data is `c->dwarf.loc[]`, `c->dwarf.ip`, and `c->dwarf.cfa`.

## Control Flow
The scalar accessor switches over supported GPRs, CR fields, and special registers, special-cases `UNW_TDEP_IP` as a cached-IP update/read, and treats `UNW_TDEP_SP` as read-only CFA. The FP accessor splits FPRs and vector registers and uses the corresponding DWARF helper (`dwarf_getfp`/`dwarf_getvr`, etc.).

## Dependencies
Depends on `unwind_i.h` and the common DWARF get/put helpers.

## Integration Points
Used underneath stepping, save-location queries, machine-state copy-out, and any external register inspection of PPC64 cursors.

## Risks
Main risks are register-class misrouting and stale proc-info cache if IP writes do not invalidate `pi_valid` correctly.

## Test/Build Signals
Runtime signal is correct reading/writing of scalar, FP, and vector registers and correct cache invalidation on IP mutation.
