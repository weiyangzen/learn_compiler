# Research: sources/linux/lib/crc/x86/crc-t10dif.h

## Purpose
This header provides the x86 accelerated CRC-T10DIF arch hook. It routes suitable buffers to PCLMUL/VPCLMUL CRC16-MSB routines and falls back to the generic T10DIF implementation otherwise.

## Important APIs/data structures
`crc_t10dif_arch(u16 crc, const u8 *p, size_t len)` is the inline arch implementation used by the generic CRC-T10DIF layer. `crc_t10dif_mod_init_arch()` is exposed through a macro so the parent module can call architecture initialization. A `have_pclmulqdq` static key controls whether the fast path is even considered. `DECLARE_CRC_PCLMUL_FUNCS(crc16_msb, u16)` declares the assembly-backed CRC16-MSB variants and static call.

## Control flow
`crc_t10dif_arch()` invokes `CRC_PCLMUL` with the `crc16_msb_0x8bb7_consts` constants. When the macro declines the fast path because of size, feature, or SIMD-context constraints, control falls through to `crc_t10dif_generic()`. Initialization enables the static key when `X86_FEATURE_PCLMULQDQ` is present, then updates the static call to AVX-512 or AVX2 VPCLMUL when supported.

## Dependencies
The file depends on `crc-pclmul-template.h`, CPU feature detection, static branches, static calls, and generic CRC-T10DIF symbols supplied by the including CRC module.

## Integration points
It integrates with `crc16-msb-pclmul.S` for assembly implementations and with the CRC-T10DIF module through the `crc_t10dif_arch` and `crc_t10dif_mod_init_arch` naming convention.

## Risks
The header assumes the PCLMUL constants match the T10DIF polynomial `0x8bb7`. Feature dispatch must remain synchronized with assembly availability. SIMD use is constrained by `irq_fpu_usable()`, so callers must tolerate fallback in interrupt-like contexts.

## Test/build signals
Build success requires the `crc16_msb_*` assembly symbols and constants. Functional tests should compare all lengths, especially below 16 bytes and above 16 bytes, against `crc_t10dif_generic()` on PCLMUL and non-PCLMUL systems.
