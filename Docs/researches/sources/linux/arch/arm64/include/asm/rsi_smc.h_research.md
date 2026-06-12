# Research: sources/linux/arch/arm64/include/asm/rsi_smc.h

## Purpose
This header defines the raw Realm Services Interface SMC ABI for arm64 Realms, including function IDs, status codes, memory-state flags, and the aligned Realm configuration structure.

## Important APIs/data structures
Key definitions include `RSI_ABI_VERSION_MAJOR/MINOR`, `RSI_SUCCESS`, `RSI_ERROR_*`, `RSI_INCOMPLETE`, the `SMC_RSI_FID(n)` constructor, and all exported function IDs such as `SMC_RSI_ABI_VERSION`, `SMC_RSI_REALM_CONFIG`, `SMC_RSI_IPA_STATE_SET`, and `SMC_RSI_ATTESTATION_TOKEN_CONTINUE`. The main data structure is `struct realm_config`, which uses padded unions and `__aligned(0x1000)` to satisfy the RMM layout contract. It also defines RIPAS flags like `RSI_NO_CHANGE_DESTROYED`, `RSI_CHANGE_DESTROYED`, `RSI_ACCEPT`, and `RSI_REJECT`.

## Control flow
There is no runtime logic here; the file is a pure ABI contract. The detailed comments specify argument/result register assignments for each SMC.

## Dependencies
It depends on `linux/arm-smccc.h` and standard type/layout support. The non-assembler section exposes `struct realm_config`; assembler code sees only the constants.

## Integration points
`asm/rsi_cmds.h` uses all of these IDs and codes to build actual helper functions. Realm firmware/RMM implementations must match this layout and numbering exactly. The aligned `realm_config` structure is passed via `virt_to_phys()` by the command wrappers.

## Risks
This is high-risk ABI surface despite its simplicity. Function-ID changes, status-code drift, or structure-layout mismatch would break guest/firmware communication immediately. The 4 KiB alignment requirement on `struct realm_config` is explicit and easy to violate if the declaration changes.

## Test/build signals
Build signals are mostly compile/link success for Realm-enabled code. Real validation comes from end-to-end interoperability with RMM: version queries, configuration retrieval, attestation flows, and RIPAS operations. The detailed comments serve as the primary maintenance aid.
