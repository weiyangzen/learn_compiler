# Research: sources/linux/arch/s390/include/uapi/asm/sie.h

## Purpose
Provides macro tables and simple decode helpers for interpreting s390 SIE intercepts, diagnose codes, SIGP orders, and intercepted instructions in user-visible tooling.

## Important APIs/data structures
The file is macro-driven. `diagnose_codes`, `sigp_order_codes`, `icpt_prog_codes`, `icpt_insn_codes`, and `sie_intercept_code` expand to table initializers. `INSN_DECODE_IPA0`, `INSN_DECODE`, and `icpt_insn_decoder()` implement a constrained instruction-key decoder that does not need full parser logic.

## Control flow
There is no executable function body, but `icpt_insn_decoder()` encodes a dispatch path: inspect the high byte (`ipa0`), then derive a stable lookup key for the matching mnemonic table entry. The design explicitly avoids `switch`/`if` so that userspace generators can parse the macros mechanically.

## Dependencies
This header is intentionally self-contained so it can be consumed by tooling, tracepoint definitions, or user code without deep kernel dependencies.

## Integration points
Used by virtualization and tracing layers that need symbolic names for intercepted instructions and exit reasons, especially around KVM/SIE diagnostics.

## Risks
Because macro tables are duplicated knowledge about architectural encodings, stale entries are the main maintenance risk. Any mismatch between decode key generation and table entries would produce misleading diagnostics instead of hard failures.

## Test/build signals
Build signal is successful macro expansion in table initializers and trace declarations. Runtime signal is human-facing: traces, logs, and tooling should show the correct mnemonic for a given intercept code.
