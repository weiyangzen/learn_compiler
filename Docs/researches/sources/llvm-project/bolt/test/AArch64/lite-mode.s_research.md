# Research: sources/llvm-project/bolt/test/AArch64/lite-mode.s

## Purpose

`lite-mode.s` is an AArch64 assembly lit test that checks that in lite mode llvm-bolt updates function references in non-optimized code. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `_start`
- `.L0`
- `cold_function`
- `far_func`
- `cmp`
- `b.eq`
- `bl`
- `ret`
- `cold_function`
- `movz`
- `movk`
- `adrp`
- `add`
- `ldr`
- `nop`
- `b`
- `AArch64 relocation markers or dummy relocation records`

The test harness directives are also part of the data model:
- `no local REQUIRES/UNSUPPORTED/XFAIL directive`
- `llvm-mc`
- `link_fdata`
- `llvm-strip`
- `clang`
- `llvm-bolt`
- `llvm-objdump`
- `FileCheck`
- `llvm-readelf`
- `--defsym`
- `--strip-unneeded`
- `--data`
- `--lite`
- `--compact-code-model`
- `--disassemble-symbols=cold_function`
- `--check-prefix=CHECK-INPUT`
- `--disassemble-symbols=_start.org.0`
- `--check-prefix=CHECK-PATCH`
- `--check-prefix=CHECK-COMPACT`
- `--check-prefix=CHECK-FDE`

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
- CHECK-COMPACT-NOT: <_start.org.0>
- CHECK-FDE: 6
- CHECK-PATCH-LABEL: <_start.org.0>
- CHECK-PATCH-NEXT: adrp x16
- CHECK-PATCH-NEXT: add x16, x16,
- CHECK-PATCH-NEXT: br x16
- CHECK: Disassembly of section .bolt.org.text:
- CHECK-LABEL: <cold_function>
- CHECK-INPUT-NOT: movk x0, #0x0{{$}}
- CHECK: movk x0, #0x0{{$}}

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
