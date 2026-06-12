# Research: sources/linux/arch/arm64/include/asm/text-patching.h

## Purpose
This header declares the arm64 instruction text-patching primitives used by alternatives, static calls, and other runtime code modification mechanisms.

## Important APIs/data structures
Important functions are `aarch64_insn_read()`, `aarch64_insn_write()`, `aarch64_insn_write_literal_u64()`, `aarch64_insn_set()`, `aarch64_insn_copy()`, `aarch64_insn_patch_text_nosync()`, and `aarch64_insn_patch_text()`.

## Control flow
The header is declarative, but the API naming shows two synchronization levels: single-address patching without synchronization, and multi-address text patching with higher-level coordination. The literal-write helper is specialized for 64-bit embedded data.

## Dependencies
It depends on `linux/types.h`.

## Integration points
Alternative patching, static-call updates, branch workaround installation, and other live text modifications on arm64 use these declarations.

## Risks
Live text patching is inherently dangerous. Callers must understand which helper performs synchronization and instruction-cache maintenance. ABI drift between these declarations and the implementation would compromise kernel text safety.

## Test/build signals
Validation comes from successful alternative patching, static-call updates, and runtime code modification on boot and hot paths. There are no self-checks in the header.
