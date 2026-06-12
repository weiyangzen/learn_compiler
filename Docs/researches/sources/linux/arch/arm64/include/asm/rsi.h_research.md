# Research: sources/linux/arch/arm64/include/asm/rsi.h

## Purpose
This header provides higher-level arm64 Realm Services Interface helpers used by code running in a Realm to query Realm presence and change RIPAS state over physical address ranges.

## Important APIs/data structures
Important items are `RSI_PDEV_NAME`, `DECLARE_STATIC_KEY_FALSE(rsi_present)`, `arm64_rsi_init()`, `arm64_rsi_is_protected()`, `is_realm_world()`, `rsi_set_memory_range()`, and the specialized wrappers `rsi_set_memory_range_protected()`, `rsi_set_memory_range_protected_safe()`, and `rsi_set_memory_range_shared()`.

## Control flow
`is_realm_world()` is a static-branch probe on `rsi_present`. `rsi_set_memory_range()` loops until `start == end`, repeatedly invoking `rsi_set_addr_range_state()` and advancing `start` to the returned `top`. It rejects malformed progress (`top < start` or `top > end`) and any nonzero return code with `-EINVAL`. The specialized wrappers choose RIPAS target state and destruction flags appropriate for protected RAM, safe protected RAM, or shared/empty memory.

## Dependencies
It depends on `asm/rsi_cmds.h` for the SMC wrappers and RIPAS enums, `linux/jump_label.h` for the static key, and address/errno types from standard arm64/Linux headers.

## Integration points
Realm-aware memory-management code, including protection and sharing transitions, uses these helpers. `asm/pgtable-prot.h` also checks `is_realm_world()` when selecting the non-secure shared mapping protection. The actual SMC ABI lives in `rsi_cmds.h` and `rsi_smc.h`.

## Risks
The range update loop assumes the firmware/RMM always returns monotonic progress. If the returned `top` is wrong, callers get `-EINVAL`, but an ABI mismatch here could still block all memory-state transitions. Static-branch initialization must also happen correctly or Realm-aware code will choose the wrong world assumptions.

## Test/build signals
Build coverage requires Realm/CCA-enabled configurations. Runtime validation comes from successful RIPAS transitions, detection of Realm mode, and correct handling of protected/shared conversions. The static key and the loop’s return-value checks provide the main internal signals.
