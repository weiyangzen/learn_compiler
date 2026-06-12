# Research: sources/linux/arch/arc/include/asm/asserts.h

## Purpose
Declares helper APIs and macros for validating that selected ARC configuration options match actual hardware capabilities.

## Important APIs/Data Structures
- Macros/constants such as `CHK_OPT_STRICT` and `CHK_OPT_WEAK`: compile-time contract exported by this header.

## Control Flow
The runtime behavior is delegated to `chk_opt_strict()` and `chk_opt_weak()`, while the header-level control flow is macro-based: `CHK_OPT_STRICT()` panics on impossible enabled-without-hardware states and warns on disabled-but-present required features, while `CHK_OPT_WEAK()` only enforces the impossible enabled-without-hardware case.

## Dependencies
- This file is mostly self-contained within the architecture subtree and depends mainly on the standard Alpha/ARC low-level environment.

## Integration Points
This header is used by ARC feature-probing and bring-up code to fail fast when Kconfig selections do not match the machine being booted.

## Risks
- Header mistakes propagate widely because macros, inline helpers, or structure layouts are compiled into many translation units at once.
- Heavy compile-time branching increases the risk of rarely built configuration combinations drifting out of sync.

## Test/Build Signals
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
