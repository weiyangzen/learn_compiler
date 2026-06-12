# Research: sources/llvm-project/bolt/test/AArch64/function-order-hybrid.s

## Purpose

`function-order-hybrid.s` is an AArch64 assembly lit test that checks that --function-order can be combined with --reorder-functions algorithms to pin specific functions first while remaining functions are ordered by the selected algorithm. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `main`
- `func_a`
- `func_b`
- `func_d`
- `func_c`
- `main`
- `bl`
- `ret`
- `func_a`
- `func_b`
- `func_d`
- `func_c`
- `R_AARCH64_NONE`

The test harness directives are also part of the data model:
- `system-linux`
- `llvm-mc`
- `link_fdata`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `--function-order`
- `--reorder-functions`
- `--target=aarch64-unknown-linux`
- `--data`
- `--reorder-functions=exec-count`
- `--function-order=%t.order`
- `--generate-function-order=%t.genorder1`
- `--check-prefix=CHECK-HYBRID`
- `--input-file`
- `--check-prefix=CHECK-HYBRID-ORDER`
- `--reorder-functions=user.`
- `--generate-function-order=%t.genorder2`

## Control Flow

The lit pipeline assembles or compiles the source, links an AArch64 executable/shared object, runs `llvm-bolt` with scenario-specific options, and validates BOLT diagnostics or output disassembly with `FileCheck`. The expected path includes negative or warning diagnostics, so failure output is part of the contract. Profile data is synthesized with `link_fdata`, making BOLT block/function layout decisions deterministic.

Within the source itself, control is intentionally small and test-shaped. Named labels/functions create branch targets, call targets, data islands, PLT/GOT/TLS references, unwind regions, or instrumentation hook points. Dummy relocations such as `R_AARCH64_NONE`, explicit `.cfi_*` directives, and padding directives force BOLT into the desired relocation, layout, debug, or control-flow recovery mode.

## Dependencies

This test depends on the AArch64 LLVM backend, BOLT, the lit substitutions used in `RUN:` lines, and any requested platform features listed in `REQUIRES`. It may also depend on linker behavior (`-Wl,-q`, PIE/static/shared mode, section placement, branch-protection flags), DWARF/CFI emission, or generated fdata when those appear in the command lines.

## Integration Points

The file integrates with BOLT's AArch64 disassembler, CFG recovery, relocation scanner, binary emitter, instrumentation runtime hooks, branch relaxation, inliner, debug updater, and ELF writer according to the options in the test. Its `FileCheck` lines act as the integration contract between source-level intent and BOLT's printed CFG, diagnostics, rewritten binary, or object-tool output.

## Risks

The scenario is sensitive to assembler/linker layout, instruction range limits, and exact symbol names. A small source edit can move branch targets, alter relaxation opportunities, hide a constant island, or change whether BOLT treats a function as simple. Negative tests must keep matching the intended error rather than failing earlier due to an unrelated toolchain change.

## Test/Build Signals

Primary signals are successful execution of the embedded lit `RUN:` pipeline and stable `FileCheck` matches. Representative expected checks include:
- CHECK-HYBRID: BOLT-INFO: hybrid mode: functions from
- CHECK-HYBRID-SAME: order file will be pinned first,
- CHECK-HYBRID-SAME: remaining functions ordered by exec-count
- CHECK-HYBRID: BOLT-INFO: 2 functions pinned by order file
- CHECK-HYBRID-ORDER: func_b
- CHECK-HYBRID-ORDER-NEXT: func_a
- CHECK-HYBRID-ORDER-NEXT: func_c
- CHECK-HYBRID-ORDER-NEXT: func_d
- CHECK-STANDALONE: BOLT-INFO: --function-order specified
- CHECK-STANDALONE-SAME: without --reorder-functions,

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
