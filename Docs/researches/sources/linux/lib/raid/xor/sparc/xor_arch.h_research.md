# Research: sources/linux/lib/raid/xor/sparc/xor_arch.h

## Purpose

Defines SPARC XOR initialization for SPARC32 and SPARC64.

## Important APIs and Data Structures

- On SPARC64 declares `xor_block_VIS` and `xor_block_niagara`.
- On SPARC32 declares `xor_block_SPARC`.
- `arch_xor_init()` either forces a SPARC64 template or registers SPARC32 templates.

## Control Flow

- SPARC64 checks `tlb_type` and `sun4v_chip_type`; Niagara chips force `xor_block_niagara`, others force `xor_block_VIS`.
- SPARC32 registers generic scalar templates plus `SPARC` for benchmarking.

## Dependencies

- Depends on `<asm/spitfire.h>` on sparc64.
- Consumes generic templates and architecture template symbols.

## Integration Points

- Included by `xor-core.c`.
- Encodes CPU-family selection for `xor-sparc64.S` and fallback calibration for SPARC32.

## Risks

- Wrong chip detection can force an incompatible or slower assembly implementation.
- The SPARC64 path bypasses calibration entirely.

## Test and Build Signals

- Build signal is successful SPARC32 and SPARC64 conditional compilation.
- Runtime signal is boot logs using `Niagara`, `VIS`, or calibrated SPARC32 templates as expected.
