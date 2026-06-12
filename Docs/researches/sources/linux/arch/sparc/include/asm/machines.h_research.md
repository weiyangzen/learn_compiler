# Research: sources/linux/arch/sparc/include/asm/machines.h

## Purpose
Defines how to decode the machine-type byte from IDPROM and maps architecture/type nibbles to known SPARC and LEON machine classes.

## Important APIs/Data Structures
- `struct Sun_Machine_Models`.
- Bit masks `SM_ARCH_MASK` and `SM_TYP_MASK`.
- Architecture identifiers such as `M_LEON`, `SM_SUN4M`, `SM_SUN4M_OBP`.
- Specific machine IDs including `M_LEON3_SOC`, `SM_4M_SS60`, `SM_4M_SS50`, and `SM_4M_SS40`.

## Control Flow
Consumers mask the `id_machtype` byte from `struct idprom`, first identify the architecture family, then refine to the machine subtype when meaningful.

## Dependencies
- Semantically depends on `idprom.h`.

## Integration Points
Early platform setup and machine-specific quirk selection use these constants after IDPROM has been read.

## Risks
Legacy machine tables are inherently incomplete and easy to bit-rot. Misclassification can route boot into the wrong board support path.

## Test/Build Signals
Build signal is successful machine-detection code compilation. Runtime signal is correct identification of legacy Sun and LEON systems.
