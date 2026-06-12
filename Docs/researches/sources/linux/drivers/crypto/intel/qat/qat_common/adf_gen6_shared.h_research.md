# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_shared.h

## Purpose
Declares the shared GEN6 wrapper entry points that expose reused GEN4/common implementations to the rest of the driver stack.

## Important APIs/Data Structures
Function declarations for PF/VF ops init, CSR ops init, compressed/non-config device setup, and VF migration ops init.

## Control Flow
Header only; no runtime control flow. Consumers include it to bind GEN6 hardware-data callbacks.

## Dependencies
Only forward declarations are present, keeping compile-time coupling light.

## Integration Points
Included by GEN6-specific hardware description code that wants the shared wrappers from `adf_gen6_shared.c`.

## Risks
If the wrapper implementation changes without corresponding declaration updates, consumers may get mismatched prototypes. Otherwise this is low-risk glue.

## Test/Build Signals
Build signal is clean inclusion in GEN6 device code.
