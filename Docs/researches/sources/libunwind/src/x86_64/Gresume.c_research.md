# Research: sources/libunwind/src/x86_64/Gresume.c

## Purpose
Restores machine state from an x86_64 unwind cursor and resumes execution through the address-space-specific resume hook.

## Important APIs/Data Structures
`unw_resume()`, `x86_64_local_resume()`, `establish_machine_state()`, `tdep_access_reg()`, `tdep_access_fpreg()`, `setcontext()`, `x86_64_sigreturn()`.

## Control Flow
First copies every visible register from the cursor into the target address space, then adjusts RSP by `args_size` when needed. Local-only resume either returns via `x86_64_sigreturn()` for signal contexts or by `setcontext()` for ordinary contexts; the generic path delegates to `as->acc.resume`.

## Dependencies
Uses [offsets.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/offsets.h), [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h), and generic libunwind address-space accessors.

## Integration Points
This is the backend counterpart to tests such as `Gtest-resume-sig`, `Gtest-exc`, and IA64 resume-oriented tests. `Lresume.c` instantiates the local-only translation unit.

## Risks
Resume correctness depends on register accessors agreeing with the backend register map, especially around signal contexts and stack adjustments. FP registers are skipped if unsupported by the backend.

## Test/Build Signals
Resume-focused targets in `tests/Makefile.am` include `Gtest-resume-sig`, `Ltest-resume-sig`, `Gtest-exc`, and `Ltest-exc`.
