# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_mcr.h

## Purpose
`xe_gt_mcr.h` declares MCR steering initialization and register access helpers, plus iteration macros that expose DSS steering information to callers.

## Important APIs and Data Structures
The header declares MCR init/default functions, unicast/multicast read/write helpers, nonterminated steering lookup, steering dump, DSS steering conversion, and `for_each_dss_steering`, `for_each_geometry_dss`, `for_each_compute_dss` macros. It uses `struct xe_reg_mcr`, `struct drm_printer`, and GT topology predicates.

## Control Flow
Callers initialize MCR support during GT bring-up, then use read/write helpers for replicated registers or DSS iteration macros when programming per-DSS state.

## Dependencies
The header includes register definitions and GT topology helpers because the macros call topology iteration/predicate functions.

## Integration Points
Consumed by GT init, GT workarounds, default LRC capture, debugfs, and any code that touches MCR registers or per-DSS state.

## Risks
The access helpers assume non-VF use and appropriate forcewake held by the caller. Iteration macros depend on topology masks already being initialized.

## Test and Build Signals
Compilation verifies macro and declaration availability. Runtime validation is successful MCR register programming and debugfs steering dumps.
