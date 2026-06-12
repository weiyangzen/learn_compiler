# Research: sources/linux/drivers/crypto/atmel-tdes-regs.h

## Purpose
Defines the register offsets and control bitfields for the Atmel TDES/DES/XTEA hardware block, including core cipher configuration, interrupt bits, IV/key/data registers, and PDC DMA control registers.

## Important APIs/Data Structures
- Core offsets: `TDES_CR`, `TDES_MR`, `TDES_ISR`, `TDES_IMR`, `TDES_KEY*`, `TDES_IDATA*`, `TDES_ODATA*`, `TDES_IV*`.
- Mode bits for encrypt/decrypt, DES vs 3DES vs XTEA selection, 2-key vs 3-key mode, source mode, opmode, feedback size, and control-key fields.
- Interrupt bits for data readiness, RX/TX completion, buffer events, and underrun causes.
- XTEA rounds register `TDES_XTEARNDR`.
- Version register `TDES_HW_VERSION`.
- PDC DMA registers `TDES_RPR`, `TDES_TPR`, `TDES_RNPR`, `TDES_TNPR`, `TDES_PTCR`, `TDES_PTSR`.

## Control Flow
This header has no executable behavior. It supplies the symbolic register map that a TDES driver would use to reset the engine, load keys and IVs, choose DES/3DES/XTEA modes, and drive interrupt or PDC-based transfers.

## Dependencies
- Pure macro header with no direct dependencies beyond standard kernel preprocessor support.
- In this subset it is a standalone definition file and is not paired with a TDES implementation source file.

## Integration Points
- Serves as the hardware contract for any Atmel TDES-capable driver in the tree.
- Its layout mirrors the style of `atmel-aes-regs.h` and `atmel-sha-regs.h`, suggesting reuse in similar queueing/DMA driver patterns.

## Risks
- Because there is no local implementation file in this subset, drift between these constants and any external consumer would be easy to miss during focused research.
- Duplicated numeric values for `TDES_RNPR`/`TDES_TNPR` and `TDES_RNCR`/`TDES_TNCR` reflect hardware layout assumptions that must stay consistent with actual datasheet behavior.

## Test/Build Signals
- Primary signals are compile-time inclusion and successful macro use by downstream consumers elsewhere in the kernel.
- Runtime signals would be indirect through a TDES driver’s correct register programming, interrupt handling, and DMA operation.
