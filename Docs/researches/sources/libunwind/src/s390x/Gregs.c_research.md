# Research: sources/libunwind/src/s390x/Gregs.c

## Purpose
Implements S390X cursor register access over stored DWARF locations. It handles scalar and floating-point classes and encodes S390X-specific read-only rules for CFA and `R15`.

## Important APIs/Data Structures
Important APIs are `tdep_access_reg()` and `tdep_access_fpreg()`. Important state is `c->dwarf.loc[]`, `c->dwarf.cfa`, and the current IP location.

## Control Flow
The scalar accessor special-cases `UNW_S390X_CFA` as a read-only view of `c->dwarf.cfa`, allows ordinary GPR/IP access through stored DWARF locations, but makes `R15` readable only. The FP accessor validates the FPR range and uses `dwarf_getfp()`/`dwarf_putfp()`.

## Dependencies
Depends on `unwind_i.h` and the common DWARF helper layer.

## Integration Points
Used underneath stepping, save-location queries, machine-state restore, and external register inspection on S390X cursors.

## Risks
Main risks are convention-specific mutability rules and dependence on accurate DWARF locations.

## Test/Build Signals
Runtime signal is correct handling of CFA, IP, `R15`, and FPR access on live cursors.
