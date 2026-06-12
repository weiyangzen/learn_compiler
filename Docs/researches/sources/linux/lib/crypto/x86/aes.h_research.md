# Research: sources/linux/lib/crypto/x86/aes.h

## Purpose
This header provides x86 architecture hooks for the generic AES library, selecting AES-NI implementations for key expansion, encryption, and decryption when CPU features and kernel FPU state permit.

## Important APIs/Data Structures
It declares AES-NI assembly functions for AES-128/AES-256 key expansion and block encrypt/decrypt. `have_aes` is a `__ro_after_init` static key enabled at module init when `X86_FEATURE_AES` is present. Local hook functions are `aes_preparekey_arch()`, `aes_encrypt_arch()`, and `aes_decrypt_arch()`.

## Control Flow
`aes_preparekey_arch()` chooses AES-NI for AES-128 and AES-256 if `have_aes` is true and `irq_fpu_usable()` permits SIMD; otherwise it calls `aes_expandkey_generic()`. `aes_encrypt_arch()` and `aes_decrypt_arch()` similarly wrap AES-NI calls in `kernel_fpu_begin()`/`kernel_fpu_end()` or fall back to generic block functions. `aes_mod_init_arch()` enables the static key once at boot/module initialization.

## Dependencies
The header depends on `<asm/fpu/api.h>`, x86 CPU feature detection, static keys, AES key data structures from the including generic AES source, and generic fallback functions. It assumes inclusion into the AES implementation where hook macro names such as `aes_mod_init_arch` are honored.

## Integration Points
Defining `aes_mod_init_arch` makes the generic AES module call the x86 init hook. Defining local `aes_*_arch` functions overrides generic weak/default paths in the include pattern used by `lib/crypto/aes.c`.

## Risks
FPU context checks are mandatory; calling AES-NI without usable FPU state would corrupt task or interrupt state. AES-192 always uses generic key expansion even if encrypt/decrypt later use AES-NI-compatible key layout. Static-key state is global, so hotplug or unusual CPU feature asymmetry must be handled by broader x86 policy.

## Test/Build Signals
Build success confirms the header's hooks match the generic AES include contract. Runtime AES tests should pass on both AES-NI and fallback paths; CPU feature absence should still exercise generic code successfully.
