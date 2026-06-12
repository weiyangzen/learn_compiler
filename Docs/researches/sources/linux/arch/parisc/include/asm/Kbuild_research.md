# Research: sources/linux/arch/parisc/include/asm/Kbuild

## Purpose
Kbuild manifest for generated and generic PARISC asm headers.

## Important APIs/Data Structures
Key build variables: `generated-y`, `generated-y`, `generic-y`, `generic-y`, `generic-y`, `generic-y`, `generic-y`.

## Control Flow
There is no runtime flow; kbuild reads `generated-y` and `generic-y` lists to decide which headers to synthesize locally and which generic asm headers to re-export.

## Dependencies
Build-time dependencies come through kbuild variables and inherited toolchain settings, including `generated-y`, `generated-y`, `generic-y`, `generic-y`, `generic-y`, `generic-y`, `generic-y`.

## Integration Points
Feeds the header generation/export phase for the architecture include tree.

## Risks
A stale list breaks build reproducibility by hiding required generated headers or by failing to expose generic fallbacks expected by common code.

## Test/Build Signals
Signals are successful header generation and include resolution during a normal kernel build.
