# Research: sources/linux/drivers/crypto/caam/desc.h

## Purpose
This header is the CAAM descriptor vocabulary. It defines command encodings, protocol identifiers, algorithm selectors, FIFO formats, scatter/gather flags, jump conditions, math operations, and many protocol-specific constants used to build descriptors for the hardware.

## Important APIs/Data Structures
- Command encoding macros: `CMD_*`, `CLASS_*`, `HDR_*`, `KEY_*`, `LDST_*`, `FIFOLD_*`, `FIFOST_*`, `SQIN_*`, `SQOUT_*`, `JUMP_*`, `MATH_*`.
- Scatter/gather and descriptor geometry constants: `SEC4_SG_*`, `MAX_CAAM_DESCSIZE`, `KEK_BLOCKSIZE`.
- Protocol and algorithm selectors: `OP_PCLID_*`, `OP_ALG_ALGSEL_*`, `OP_ALG_AAI_*`, `OP_ALG_AS_*`.
- PKHA, NFIFO, and frame descriptor command constants.

## Control Flow
There is no runtime logic, but nearly all runtime descriptor construction in the CAAM driver depends on these bitfields. Callers combine macros into 32-bit command words and feed them through helpers from `desc_constr.h`, which then become descriptors executed by JR, QI, or DECO hardware paths.

## Dependencies
- Standalone macro header; it deliberately contains no C functions and minimal type coupling.

## Integration Points
- Included by `desc_constr.h`, `error.h`, `jr.c`, `qi.h`, and many other algorithm-specific files.
- Provides the shared contract between software-built descriptors and the CAAM hardware decoder.

## Risks
- Macro density is high and mistakes are easy: many fields overlap, some meanings depend on command class, and protocol IDs span legacy plus vendor-specific encodings.
- Because the header is effectively a hardware ABI, incorrect edits can break multiple unrelated algorithms without local compiler help.

## Test/Build Signals
- No direct runtime signals; correctness is inferred through successful descriptor execution across all CAAM users.
- Compilation failures are the only immediate feedback if symbols are removed or renamed.
