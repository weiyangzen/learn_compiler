# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-aead.h

## Purpose
- Declares the EIP93 AEAD algorithm template symbols and the AEAD result callback used by the EIP93 driver family.
- Serves as the public cross-file contract that lets `eip93-main.c` collect AEAD algorithms without needing their definitions in the registration unit.

## Important APIs/Data Structures
- Exposes `extern struct eip93_alg_template ...` declarations for each AEAD ciphersuite variant the driver expects to register.
- Declares `eip93_aead_handle_result(struct crypto_async_request *async, int err)`, which is the AEAD-specific completion handler called from the interrupt-driven result path.
- Does not define new structs locally; instead it assumes `struct eip93_alg_template` is already visible through prior inclusion of EIP93 core headers.

## Control Flow
- There is no executable logic in this header; its effect is compile-time linkage.
- `eip93-main.c` includes it to populate the top-level `eip93_algs[]` registration table with AEAD templates.
- `eip93-main.c` also routes result descriptors with `EIP93_DESC_AEAD` to `eip93_aead_handle_result()`, so this declaration participates in the runtime dispatch path even though the implementation lives in `eip93-aead.c`.

## Dependencies
- Implicitly depends on prior visibility of `struct eip93_alg_template` and `struct crypto_async_request`.
- Couples directly to `eip93-aead.c` symbol names and to the algorithm inventory expected by `eip93-main.c`.

## Integration Points
- Acts as the linkage seam between AEAD implementation code and the platform driver's centralized algorithm registration array.
- The declared callback integrates with the generic result handling in `eip93-main.c`, which chooses completion helpers by descriptor flag.

## Risks
- The header declares templates such as `eip93_alg_authenc_hmac_md5_ctr_aes`, `..._sha1_ctr_aes`, and several `..._ecb_null` variants that are not defined in the listed `eip93-aead.c`; that mismatch is a maintenance hazard and would become a link failure if any of those symbols were referenced.
- Because the header omits explicit includes for the types it names, inclusion order matters; indirect compilation success depends on upstream headers bringing in the required declarations first.

## Test/Build Signals
- The primary build signal is whether the EIP93 objects compile and link with a consistent set of `extern` declarations and definitions.
- Runtime signals come indirectly from successful AEAD registration in `eip93-main.c`; this header itself contributes only symbol exposure, not behavior.
