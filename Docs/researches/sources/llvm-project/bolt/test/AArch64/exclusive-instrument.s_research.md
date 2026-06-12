# Research: sources/llvm-project/bolt/test/AArch64/exclusive-instrument.s

## Purpose

`exclusive-instrument.s` is an AArch64 assembly lit test that checks that the foo function having exclusive memory access instructions won't be instrumented. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `foo`
- `.Lret`
- `_start`
- `case1`
- `case2`
- `case2_load`
- `case2_store`
- `case3`
- `case4`
- `case4_load`
- `case4_load_next`
- `case5`
- `foo`
- `ldaxr`
- `cbnz`
- `stlxr`
- `cbz`
- `clrex`
- `ret`
- `mov`
- `bl`
- `case1`
- `str`
- `ldxr`
- `AArch64 relocation markers or dummy relocation records`

The test harness directives are also part of the data model:
- `system-linux,bolt-runtime,target=aarch64{{.*}}`
- `llvm-mc`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `BOLT or LLVM command-line options under test`

## Control Flow

The lit pipeline assembles or compiles the source, links an AArch64 executable/shared object, runs `llvm-bolt` with scenario-specific options, and validates BOLT diagnostics or output disassembly with `FileCheck`.

Within the source itself, control is intentionally small and test-shaped. Named labels/functions create branch targets, call targets, data islands, PLT/GOT/TLS references, unwind regions, or instrumentation hook points. Dummy relocations such as `R_AARCH64_NONE`, explicit `.cfi_*` directives, and padding directives force BOLT into the desired relocation, layout, debug, or control-flow recovery mode.

## Dependencies

This test depends on the AArch64 LLVM backend, BOLT, the lit substitutions used in `RUN:` lines, and any requested platform features listed in `REQUIRES`. It may also depend on linker behavior (`-Wl,-q`, PIE/static/shared mode, section placement, branch-protection flags), DWARF/CFI emission, or generated fdata when those appear in the command lines.

## Integration Points

The file integrates with BOLT's AArch64 disassembler, CFG recovery, relocation scanner, binary emitter, instrumentation runtime hooks, branch relaxation, inliner, debug updater, and ELF writer according to the options in the test. Its `FileCheck` lines act as the integration contract between source-level intent and BOLT's printed CFG, diagnostics, rewritten binary, or object-tool output.

## Risks

The scenario is sensitive to assembler/linker layout, instruction range limits, and exact symbol names. A small source edit can move branch targets, alter relaxation opportunities, hide a constant island, or change whether BOLT treats a function as simple. Negative tests must keep matching the intended error rather than failing earlier due to an unrelated toolchain change.

## Test/Build Signals

Primary signals are successful execution of the embedded lit `RUN:` pipeline and stable `FileCheck` matches. Representative expected checks include:
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function foo
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function foo
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function foo
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function case1
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function case2
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function case2
- CHECK: BOLT-INSTRUMENTER: function case3 has exclusive store without corresponding load. Ignoring the function.
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function case4
- CHECK: BOLT-INSTRUMENTER: function case4 has two exclusive loads. Ignoring the function.
- CHECK: BOLT-INSTRUMENTER: skip BB {{.*}} due to exclusive instruction in function case5

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
