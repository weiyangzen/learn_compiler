# Research: sources/llvm-project/bolt/test/AArch64/inline-armv8.3-tailcall.s

## Purpose

`inline-armv8.3-tailcall.s` is an AArch64 assembly lit test that checks that inlining functions with fused pointer-auth-and-return instructions into a location with a tailcall is properly handled by BOLT. Because _Z3barP1A ends in a tailcall, we don't remove the return instruction from the inlined block. Therefore, we should see a retaa, and not an autiasp. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `_Z3fooP1A`
- `_Z3barP1A`
- `main`
- `paciasp`
- `ldr`
- `retaa`
- `stp`
- `mov`
- `b`
- `main`
- `ret`
- `AArch64 relocation markers or dummy relocation records`

The test harness directives are also part of the data model:
- `system-linux`
- `llvm-mc`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `--inline-all`
- `--print-inline`
- `--print-only=_Z3barP1A`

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
- CHECK: BOLT-INFO: inlined 0 calls at 1 call sites in 2 iteration(s). Change in binary size: 12 bytes.
- CHECK: Binary Function "_Z3barP1A" after inlining {
- CHECK-NOT: bl	_Z3fooP1A
- CHECK: mov	x29, sp
- CHECK-NEXT: paciasp
- CHECK-NEXT: ldr	x8, [x0]
- CHECK-NEXT: ldr	w0, [x8]
- CHECK-NEXT: retaa

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
