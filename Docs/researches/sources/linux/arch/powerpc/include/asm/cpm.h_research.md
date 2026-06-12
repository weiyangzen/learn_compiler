# Research: sources/linux/arch/powerpc/include/asm/cpm.h

## Purpose
Provides the arch-level include alias for Freescale CPM support.

## Important APIs/data structures
The file exports the contents of `soc/fsl/cpm.h` unchanged and adds no local declarations.

## Control flow
No local logic exists. Inclusion simply forwards users to the SoC-layer CPM definitions.

## Dependencies
Depends entirely on `soc/fsl/cpm.h`.

## Integration points
Used by legacy PowerPC arch headers such as `cpm1.h` and `cpm2.h` to keep include paths stable.

## Risks
Any real interface or ABI change occurs in the forwarded header, so this wrapper can mask where functionality actually lives.

## Test/build signals
Successful inclusion by CPM users is the key signal.
