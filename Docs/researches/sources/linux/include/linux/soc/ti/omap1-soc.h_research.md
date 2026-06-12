# Research: sources/linux/include/linux/soc/ti/omap1-soc.h

## Purpose
Defines OMAP1 revision, class, subclass, and type helpers for identifying OMAP15xx/16xx and specific OMAP variants.

## Important APIs/Data Structures
Macros extract revision, class, subclass, and type from `omap_rev()`. Inline predicates identify OMAP15xx, OMAP16xx, OMAP310, OMAP1510, OMAP1610, OMAP5912, OMAP1611, OMAP1621, and OMAP1710 depending on config. `cpu_class_is_omap1()` returns true.

## Control Flow
Platform code reads `omap_rev()` through these helpers and branches to SoC-specific initialization or workarounds.

## Dependencies
Depends on `omap_rev()` from OMAP platform code and OMAP config symbols controlling active predicates.

## Integration Points
OMAP1 clock, mux, board, USB, and PM code use these predicates for silicon-specific behavior.

## Risks
Wrong revision decoding can select invalid register programming. Disabled config predicates return zero, so variant paths may be unexercised in generic builds.

## Test/Build Signals
Build signals include OMAP15xx/16xx variants. Runtime signals include predicates matching hardware and variant-specific initialization succeeding.
