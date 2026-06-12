# Research: sources/linux/arch/arm64/include/asm/compiler.h

## Purpose
Collects arm64 compiler-facing helpers such as the assembly preamble string, pointer-auth stripping helpers, and a built-in return-address override that removes instruction PAC bits.

## Important APIs/Data Structures
- Functions and entry points: `asm`.
- Important macros/constants: `__ASM_COMPILER_H`, `ARM64_ASM_PREAMBLE`, `xpaclri`, `ptrauth_strip_kernel_insn_pac`, `ptrauth_strip_user_insn_pac`, `__builtin_return_address`.

## Control Flow
Logic is macro-based. `xpaclri()` conditionally emits the pointer-auth strip instruction, and the custom `__builtin_return_address` wrapper normalizes return addresses before generic code inspects them.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.
- Configuration gates visible in this file: `CONFIG_ARM64_PTR_AUTH`, `CONFIG_ARM64_PTR_AUTH_KERNEL`, `CONFIG_BUILTIN_RETURN_ADDRESS_STRIPS_PAC`.

## Integration Points
Touches low-level tracing, stack unwinding, and any code that needs a canonical instruction address in the presence of pointer authentication.

## Risks
Return-address mangling bugs can poison stack traces, ftrace, or security checks while looking superficially correct.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_PTR_AUTH`, `CONFIG_ARM64_PTR_AUTH_KERNEL`, `CONFIG_BUILTIN_RETURN_ADDRESS_STRIPS_PAC`, so meaningful coverage depends on building the relevant arm64 configurations.
