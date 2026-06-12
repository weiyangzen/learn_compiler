# Research: sources/linux/drivers/gpu/drm/i915/gt/gen7_renderclear.h

## Purpose
This header declares the Gen7 render GPR-clear batch setup helper.

## Important APIs/Data Structures
It forward-declares `struct intel_engine_cs` and `struct i915_vma`, and declares `gen7_setup_clear_gpr_bb()`.

## Control Flow
The header contains no runtime control flow. The implementation uses a NULL VMA call to return required batch size and a non-NULL VMA call to populate the batch object.

## Dependencies
Dependencies are kept to forward declarations, so users can include the header without pulling in full engine or VMA definitions.

## Integration Points
The declaration is used by code that allocates and initializes the Gen7 clear-residual batch for render engines.

## Risks
Callers must follow the implementation contract: pass the correct engine and either NULL for sizing or a sufficiently large VMA for emission.

## Test/Build Signals
Build signals are successful prototype use and linkage to `gen7_renderclear.c`. Runtime signals are covered by successful clear-batch setup and execution on supported Gen7/Haswell hardware.
