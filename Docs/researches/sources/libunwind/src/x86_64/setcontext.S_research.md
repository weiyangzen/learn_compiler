# Research: sources/libunwind/src/x86_64/setcontext.S

## Purpose
Restores a saved x86_64 context without using the system libc implementation, preserving libunwind’s expected `%rax` semantics.

## Important APIs/Data Structures
Exports `_Ux86_64_setcontext` and restores fields addressed by [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h).

## Control Flow
Restores FP state first, then reloads general registers, switches to the saved stack pointer, pushes the saved RIP, restores `%rdi`/`%rcx`, and returns into the target frame.

## Dependencies
OS-specific context offsets from [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h).

## Integration Points
Used by local resume in [Gresume.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/Gresume.c) when the cursor does not represent a signal frame.

## Risks
Like `getcontext.S`, this is ABI-sensitive assembly. Incorrect FP-state gating or field ordering would resume into subtly corrupted process state.

## Test/Build Signals
Indirectly exercised by resume tests such as `Gtest-exc` and `Gtest-resume-sig`.
