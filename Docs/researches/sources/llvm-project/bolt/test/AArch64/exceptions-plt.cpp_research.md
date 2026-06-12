# Research: sources/llvm-project/bolt/test/AArch64/exceptions-plt.cpp

## Purpose

`exceptions-plt.cpp` is a C++ lit test that Verify that PLT optimization in BOLT preserves exception-handling info. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important source-level entry points and declarations include:
- `standard or local include directives`
- `main`
- `preprocessor symbols used by the test`

The test harness directives are also part of the data model:
- `system-linux`
- `clang`
- `clangxx`
- `llvm-bolt`
- `FileCheck`
- `--plt=all`
- `--print-only=.*main.*`
- `--print-finalized`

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
- CHECK-LABEL: Binary Function
- CHECK: adrp {{.*}}__cxa_throw
- CHECK-NEXT: ldr {{.*}}__cxa_throw
- CHECK-NEXT: blr x17 {{.*}} handler: {{.*}} PLTCall:

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
