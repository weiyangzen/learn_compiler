# Research: sources/llvm-project/bolt/test/AArch64/double_jump.cpp

## Purpose

`double_jump.cpp` is a C++ lit test that A contrived example to test the double jump removal peephole. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important source-level entry points and declarations include:
- `standard or local include directives`
- `C/C++ functions in the test`
- `preprocessor symbols used by the test`

The test harness directives are also part of the data model:
- `no local REQUIRES/UNSUPPORTED/XFAIL directive`
- `clangxx`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `llvm-objdump`
- `--peepholes=double-jumps`
- `--no-print-imm-hex`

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
- CHECKBOLT: BOLT-INFO: Peephole: 1 double jumps patched.
- CHECK: <_Z3foom>:
- CHECK-NEXT: sub     sp, sp, #16
- CHECK-NEXT: str     x0, [sp, #8]
- CHECK-NEXT: ldr     [[REG:x[0-28]+]], [sp, #8]
- CHECK-NEXT: cmp     [[REG]], #0
- CHECK-NEXT: b.eq    {{.*}} <_Z3foom+0x34>
- CHECK-NEXT: add     [[REG]], [[REG]], #1
- CHECK-NEXT: add     [[REG]], [[REG]], #1
- CHECK-NEXT: cmp     [[REG]], #2

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
