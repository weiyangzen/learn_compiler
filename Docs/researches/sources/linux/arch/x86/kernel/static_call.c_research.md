# Research: sources/linux/arch/x86/kernel/static_call.c

## Purpose
Implements x86 text patching for the kernel static call infrastructure. It rewrites call sites and trampolines into direct calls, jumps, returns, conditional branches, or NOPs depending on static-call state.

## Important APIs and Data Structures
- `arch_static_call_transform()` is the public patching entry point.
- `__static_call_transform()` generates and applies the final instruction bytes.
- `__static_call_validate()` sanity-checks site and trampoline opcodes.
- `__static_call_update_early()` handles boot-time trampoline initialization.
- Uses instruction templates such as `tramp_ud`, `xor5rax`, `retinsn`, and `warninsn`.

## Control Flow
The main transform path locks `text_mutex`, optionally patches the trampoline, then patches the inline site when supported. `__static_call_transform()` first classifies the target instruction type, including special handling for Jcc-tail sites, `__static_call_return0`, and `__WARN_trap`. It generates replacement bytes with `text_gen_insn()` or fixed templates and skips patching if the text already matches. Early boot uses `text_poke_early()`, while runtime uses `smp_text_poke_single()` with optional emulation bytes.

## Dependencies
Depends on core static-call metadata, x86 text-patching infrastructure, return-thunk mitigation support, and architecture instruction encoding helpers.

## Integration Points
This file is the architecture backend for generic static calls. It also deliberately coordinates with trap decoding in `traps.c` by using recognizable UD1 byte patterns for warn/static-call trampolines.

## Risks
This code rewrites live kernel text, so validation and exact opcode shape matter. Any mismatch can corrupt control flow or crash during patching. Mitigation interactions, especially rethunk fixups and early boot-before-alternatives ordering, are explicitly called out in the code.

## Test/Build Signals
Signals include successful boot with static calls enabled, correct runtime function redirection, and no unexpected `BUG()` from validation failures. Build/runtime variation depends on `CONFIG_HAVE_STATIC_CALL_INLINE` and `CONFIG_MITIGATION_RETHUNK`.
