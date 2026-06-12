# Research: sources/linux/lib/crc/x86/crc16-msb-pclmul.S

## Purpose
This assembly source instantiates the shared x86 PCLMUL CRC template for a 16-bit most-significant-bit-first CRC. It supplies the optimized code family used by CRC-T10DIF.

## Important APIs/data structures
The only visible operation is `DEFINE_CRC_PCLMUL_FUNCS(crc16_msb, /* bits= */ 16, /* lsb= */ 0)`. Through the included `crc-pclmul-template.S`, this is expected to emit the `crc16_msb_pclmul_sse`, `crc16_msb_vpclmul_avx2`, and `crc16_msb_vpclmul_avx512` functions declared by the C header.

## Control flow
The local file has no hand-written control flow beyond template instantiation. Actual folding, reduction, length handling, and vector loop structure are inherited from `crc-pclmul-template.S`, with parameters selecting 16-bit width and MSB-first bit ordering.

## Dependencies
It depends on `crc-pclmul-template.S` and the build system assembling the generated macro expansion for x86. Runtime callers depend on `crc-pclmul-template.h` and CRC-T10DIF dispatch code to select the right symbol.

## Integration points
`crc-t10dif.h` declares and dispatches to the symbols generated here using the `crc16_msb` prefix. Constants come from the CRC PCLMUL constants header selected by the caller, not this file.

## Risks
Because the file is a thin instantiation, most risk is parameter mismatch: using `lsb=0` or `bits=16` incorrectly would silently produce wrong CRCs for the caller. Symbol names must stay aligned with `DECLARE_CRC_PCLMUL_FUNCS(crc16_msb, u16)`.

## Test/build signals
Build success proves the template supports a 16-bit MSB instantiation. Runtime validation should compare CRC-T10DIF results against generic code over lengths below 16 bytes, exactly 16 bytes, unaligned buffers, and large buffers on PCLMUL-capable hardware.
