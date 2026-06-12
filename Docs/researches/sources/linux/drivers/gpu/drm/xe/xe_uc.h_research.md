# Research: sources/linux/drivers/gpu/drm/xe/xe_uc.h

## Purpose
`xe_uc.h` declares the lifecycle API for Xe microcontrollers.

## Important APIs/Data Structures
The header forward-declares `struct xe_uc` and exposes initialization, post-hwconfig, firmware hardware load, reset prepare, runtime PM, stop/start, suspend, sanitize reset, and wedged declaration functions.

## Control Flow
No control flow is present. The prototypes reflect the expected lifecycle sequence: early init, full init, post-hwconfig init, hardware load, runtime operations, reset/suspend operations, and failure handling.

## Dependencies
The header has no heavy dependencies beyond the include guard and forward declaration, keeping uC implementation details private.

## Integration Points
GT initialization, reset, suspend/resume, and wedged paths include this header to drive GuC/HuC/GSC orchestration without depending on individual firmware component internals.

## Risks
The API does not encode state transitions; callers must invoke functions in the correct driver lifecycle order and respect uC-enabled checks performed by the implementation.

## Test/Build Signals
Compile-time checks catch prototype drift. Runtime signals are produced by `xe_uc.c` through successful firmware lifecycle operations.
