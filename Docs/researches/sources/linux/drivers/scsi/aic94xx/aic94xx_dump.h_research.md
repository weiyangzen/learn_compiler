# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_dump.h

## Purpose
This header exposes debug dump entry points for the aic94xx driver while compiling them out cleanly when debug support is disabled.

## Important APIs/data structures
When `ASD_DEBUG` is defined, it declares `asd_dump_seq_state(struct asd_ha_struct *asd_ha, u8 lseq_mask)` and `asd_dump_frame_rcvd(struct asd_phy *phy, struct done_list_struct *dl)`. Otherwise it defines static inline no-op versions with the same signatures.

## Control flow
The header selects between real function declarations and no-op inline bodies at compile time. Runtime callers do not need conditional code; the debug-disabled build simply eliminates dump work.

## Dependencies
The signatures depend on forward-visible `struct asd_ha_struct`, `struct asd_phy`, and `struct done_list_struct` definitions or declarations from the include chain. `ASD_DEBUG` comes from the local Makefile via `CONFIG_AIC94XX_DEBUG`.

## Integration points
`aic94xx_hwi.c` can call dump functions in error paths regardless of debug configuration. `aic94xx_dump.c` provides the real implementations only in debug builds. This header therefore keeps diagnostic call sites simple and avoids unresolved symbols in non-debug builds.

## Risks
No-op stubs mean diagnostic side effects disappear in non-debug builds; callers must not rely on these functions for required state changes. Signature drift between this header and `aic94xx_dump.c` would only appear in debug builds for real functions, so both configurations should be compiled.

## Test/build signals
The key signals are clean builds with `CONFIG_AIC94XX_DEBUG=y` and `CONFIG_AIC94XX_DEBUG=n`. Error-path tests in debug builds should produce register/frame dumps; equivalent non-debug tests should not emit dump output and should not reference missing symbols.
