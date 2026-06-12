# Research: sources/llvm-project/bolt/test/AArch64/bti-long-jmp.s

## Purpose

`bti-long-jmp.s` is an AArch64 assembly lit test that checks that BOLT can generate BTI landing pads for targets of stubs inserted in LongJmp. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `foo`
- `.entry_bb`
- `.Lcold_bb1`
- `foo`
- `cmp`
- `b`
- `mov`
- `ret`
- `R_AARCH64_NONE`

The test harness directives are also part of the data model:
- `system-linux`
- `clang`
- `link_fdata`
- `llvm-bolt`
- `FileCheck`
- `--no-lbr`
- `--data`
- `--print-split`
- `--print-only`
- `--print-longjmp`

## Control Flow

The lit pipeline assembles or compiles the source, links an AArch64 executable/shared object, runs `llvm-bolt` with scenario-specific options, and validates BOLT diagnostics or output disassembly with `FileCheck`. Profile data is synthesized with `link_fdata`, making BOLT block/function layout decisions deterministic.

Within the source itself, control is intentionally small and test-shaped. Named labels/functions create branch targets, call targets, data islands, PLT/GOT/TLS references, unwind regions, or instrumentation hook points. Dummy relocations such as `R_AARCH64_NONE`, explicit `.cfi_*` directives, and padding directives force BOLT into the desired relocation, layout, debug, or control-flow recovery mode.

## Dependencies

This test depends on the AArch64 LLVM backend, BOLT, the lit substitutions used in `RUN:` lines, and any requested platform features listed in `REQUIRES`. It may also depend on linker behavior (`-Wl,-q`, PIE/static/shared mode, section placement, branch-protection flags), DWARF/CFI emission, or generated fdata when those appear in the command lines.

## Integration Points

The file integrates with BOLT's AArch64 disassembler, CFG recovery, relocation scanner, binary emitter, instrumentation runtime hooks, branch relaxation, inliner, debug updater, and ELF writer according to the options in the test. Its `FileCheck` lines act as the integration contract between source-level intent and BOLT's printed CFG, diagnostics, rewritten binary, or object-tool output.

## Risks

The scenario is sensitive to assembler/linker layout, instruction range limits, and exact symbol names. A small source edit can move branch targets, alter relaxation opportunities, hide a constant island, or change whether BOLT treats a function as simple. Negative tests must keep matching the intended error rather than failing earlier due to an unrelated toolchain change.

## Test/Build Signals

Primary signals are successful execution of the embedded lit `RUN:` pipeline and stable `FileCheck` matches. Representative expected checks include:
- CHECK: BOLT-INFO: Starting stub-insertion pass
- CHECK: Binary Function "foo" after long-jmp
- CHECK: cmp     x0, #0x0
- CHECK-NEXT: Successors: .LStub0
- CHECK: adrp    x16, .Ltmp0
- CHECK-NEXT: add     x16, x16, :lo12:.Ltmp0
- CHECK-NEXT: br      x16 # UNKNOWN CONTROL FLOW
- CHECK: -------   HOT-COLD SPLIT POINT   -------
- CHECK: bti     c
- CHECK-NEXT: mov     x0, #0x2

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
