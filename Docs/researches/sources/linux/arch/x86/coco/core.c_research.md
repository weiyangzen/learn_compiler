# Research: sources/linux/arch/x86/coco/core.c

## Purpose
Implements the generic x86 confidential-computing capability layer shared by SEV/SNP and TDX guests. It records the active CoCo vendor and mask, answers feature queries, translates encrypted/decrypted page-table bits, and seeds randomness for guest environments.

## Important APIs/Data Structures
- Globals `cc_vendor`, `cc_mask`, and internal `cc_flags` capture the active CoCo platform state.
- `intel_cc_platform_has` and `amd_cc_platform_has` translate generic `enum cc_attr` queries into vendor-specific policy.
- `cc_platform_has`, `cc_mkenc`, `cc_mkdec`, `cc_platform_set`, and `cc_platform_clear` are the exported generic interfaces.
- `cc_random_init` seeds the RNG from `RDRAND` when guest memory encryption is active.

## Control Flow
Callers first set `cc_vendor`/`cc_mask` elsewhere, then use `cc_platform_has` to ask generic questions such as whether guest memory is encrypted or whether string I/O must be unrolled. Address-transform helpers `cc_mkenc` and `cc_mkdec` apply vendor- and mode-specific bit semantics, including the inverted meaning used by Intel TDX and AMD vTOM. During early init, `cc_random_init` insists on gathering RDRAND-backed entropy for encrypted guests and panics if no trustworthy randomness source is available.

## Dependencies
Depends on generic `cc_platform.h`, architecture random helpers, and AMD-specific state like `sev_status`/`sme_me_mask` when AMD memory encryption is enabled.

## Integration Points
This is the architecture-neutral policy layer that other x86 code consults instead of open-coding TDX or SEV checks. Startup, MM, and device code can all phrase questions in terms of `enum cc_attr` and let this file answer them.

## Risks
The attribute mapping is security-sensitive because other code relies on it to choose encrypted versus shared memory and safe instruction sequences. The random-init path is intentionally harsh: lack of RDRAND is treated as fatal for CoCo guests.

## Test/Build Signals
Build signal is successful export of the CoCo helpers with vendor-specific code gated correctly by config. Runtime signal is consistent attribute answers, correct page-bit transforms, and a seeded RNG inside encrypted guests.
