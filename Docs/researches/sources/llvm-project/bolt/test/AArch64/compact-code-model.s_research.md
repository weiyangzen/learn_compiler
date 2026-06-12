# Research: sources/llvm-project/bolt/test/AArch64/compact-code-model.s

## Purpose

`compact-code-model.s` is an AArch64 assembly lit test that checks that llvm-bolt successfully relaxes branches for compact (<128MB) code model. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `_start`
- `.L0`
- `foo`
- `.T0`
- `.T1`
- `.T2`
- `.T3`
- `.ERROR`
- `large_function`
- `cmp`
- `b.eq`
- `bl`
- `ret`
- `foo`
- `mov`
- `large_function`
- `nop`
- `R_AARCH64_NONE`

The test harness directives are also part of the data model:
- `system-linux`
- `llvm-mc`
- `link_fdata`
- `llvm-strip`
- `clang`
- `llvm-bolt`
- `llvm-objdump`
- `FileCheck`
- `--strip-unneeded`
- `--data`
- `--split-functions`
- `--keep-nops`
- `--compact-code-model`
- `--disassemble-symbols=_start,_start.cold.0,foo,foo.cold.0`
- `--check-prefix=CHECK-NM`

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
- CHECK-NM: _start
- CHECK-NM: foo
- CHECK-NM: 0000000000124f84 T large_function
- CHECK-NM: _start.cold.0
- CHECK-NM: foo.cold.0
- CHECK: <_start>:
- CHECK: b.eq
- CHECK-NEXT: b
- CHECK-NEXT: b
- CHECK: <foo>:

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
