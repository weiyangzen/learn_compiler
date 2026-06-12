# Research: sources/linux/arch/arm64/include/asm/rsi_cmds.h

## Purpose
This header wraps individual Realm Services Interface SMC commands in C helpers, turning the raw ABI from `rsi_smc.h` into typed helper calls used by arm64 Realm code.

## Important APIs/data structures
Important definitions include `RSI_GRANULE_SHIFT`, `RSI_GRANULE_SIZE`, and `enum ripas`. Exported helpers include `rsi_request_version()`, `rsi_get_realm_config()`, `rsi_ipa_state_get()`, `rsi_set_addr_range_state()`, `rsi_attestation_token_init()`, and `rsi_attestation_token_continue()`.

## Control flow
Each helper issues one SMC call through the appropriate `arm_smccc_*` entry point and then translates return registers into C outputs. The most involved logic is in `rsi_attestation_token_init()`, which validates that the challenge buffer is non-null and between 32 and 64 bytes before copying it into SMCCC input registers; and in `rsi_set_addr_range_state()`, which treats `res.a2 != RSI_ACCEPT` as `-EPERM` even if `res.a0` carries another status. `rsi_ipa_state_get()` only writes `top`/`state` on `RSI_SUCCESS`.

## Dependencies
It depends on `linux/arm-smccc.h` for the call ABI, `asm/rsi_smc.h` for function IDs and status codes, `asm/memory.h` for `phys_addr_t`, and standard string helpers for attestation challenge packing.

## Integration points
`asm/rsi.h` builds higher-level range loops on top of `rsi_set_addr_range_state()`. Realm attestation and configuration code use the attestation and config helpers. The helpers are thin enough that they preserve the external ABI vocabulary from `rsi_smc.h`.

## Risks
These helpers sit directly on an external firmware ABI, so parameter validation and result decoding must stay synchronized with the RMM spec. The attestation helpers are especially sensitive because they assume register packing semantics and a same-CPU continuation rule. The `-EPERM` translation for rejected IPA-state changes is a policy decision that callers rely on.

## Test/build signals
Runtime validation requires an environment that actually implements RSI. Useful signals are successful ABI version negotiation, correct Realm config retrieval, monotonic IPA-state updates, and multi-call attestation-token retrieval. There are no local assertions beyond explicit argument checking for the challenge buffer.
