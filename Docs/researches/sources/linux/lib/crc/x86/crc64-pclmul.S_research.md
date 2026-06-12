# Research: sources/linux/lib/crc/x86/crc64-pclmul.S

## Purpose
This file instantiates the shared x86 PCLMUL CRC template for both 64-bit MSB-first and 64-bit LSB-first CRC families. It supplies vector implementations for CRC64-BE and CRC64-NVME.

## Important APIs/data structures
The source invokes `DEFINE_CRC_PCLMUL_FUNCS(crc64_msb, /* bits= */ 64, /* lsb= */ 0)` and `DEFINE_CRC_PCLMUL_FUNCS(crc64_lsb, /* bits= */ 64, /* lsb= */ 1)`. These emit the SSE, AVX2 VPCLMUL, and AVX-512 VPCLMUL symbols declared by `crc64.h`.

## Control flow
There is no local hand-written algorithmic flow. The included assembly template supplies vector folding and reduction, while the two macro calls specialize it for 64-bit width and the required bit ordering.

## Dependencies
It depends on `crc-pclmul-template.S` and on x86 assembler support for the template's instruction sets. Runtime dispatch and polynomial constants are external to this file.

## Integration points
`crc64.h` dispatches `crc64_msb_*` for big-endian CRC64 and `crc64_lsb_*` for NVMe CRC64, selecting optimized variants through static calls.

## Risks
Both MSB and LSB 64-bit families share one object source, so build or template breakage affects two public CRC64 hooks. The macro parameters and generated symbol prefixes must remain aligned with C declarations and polynomial constants.

## Test/build signals
Build success confirms the template supports both 64-bit variants. Runtime validation should compare CRC64-BE and CRC64-NVME results to generic implementations for short, exact 16-byte, long, and unaligned buffers on machines with different vector feature sets.
