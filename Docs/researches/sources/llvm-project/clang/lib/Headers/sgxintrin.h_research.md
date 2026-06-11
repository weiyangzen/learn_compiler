# Research: sources/llvm-project/clang/lib/Headers/sgxintrin.h

Source group: `group-004940-4438ea1fe7f5`
Grouped report: `Docs/researches/groups/group-004940-4438ea1fe7f5_research.md`

## `sources/llvm-project/clang/lib/Headers/sgxintrin.h`
Purpose: exposes Intel SGX enclave instructions through inline assembly wrappers.

Important symbols/configuration:
- Must come through `<x86intrin.h>` or `<immintrin.h>`.
- Only active when `__has_extension(gnu_asm)`.
- `__DEFAULT_FN_ATTRS` uses `target("sgx")`.
- Exports `_enclu_u32`, `_encls_u32`, `_enclv_u32`.

Dependencies:
- Uses explicit GNU inline asm with `a/b/c/d` register constraints, not compiler builtins.

Integration role:
- Low-level ABI bridge for SGX leaf invocation, returning EAX and updating a 3-element data array from EBX/ECX/EDX outputs.

Risks:
- Caller-owned `__d[]` array is both input and output register payload; misuse of size/layout would be easy.
- Inline asm ties the interface closely to x86 register ABI and GNU asm support.
- No memory clobber; behavior is limited to register and condition-code effects as declared.

Study notes:
- This file is unusual among intrinsic headers because it uses inline asm directly instead of builtins.
- Understanding the register mapping is key to using or modifying it safely.
