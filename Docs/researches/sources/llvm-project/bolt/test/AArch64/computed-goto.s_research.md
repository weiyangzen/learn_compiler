# Research: sources/llvm-project/bolt/test/AArch64/computed-goto.s

## Purpose

`computed-goto.s` is an AArch64 assembly lit test that checks that BOLT creates entry points for addresses referenced by dynamic relocations. The test also checks that BOLT can map addresses inside functions. Checks for error and entry points. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `main`
- `.Label0`
- `.Label1`
- `.Lfunc_end0`
- `.L__const.main.ptrs`
- `main`
- `adrp`
- `add`
- `ldr`
- `br`
- `mov`
- `ret`
- `R_AARCH64_RELATIVE`

The test harness directives are also part of the data model:
- `no local REQUIRES/UNSUPPORTED/XFAIL directive`
- `llvm-mc`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `llvm-readelf`
- `llvm-objdump`
- `--print-cfg`
- `--check-prefix=CHECK-ENTRIES`
- `--check-prefix=CHECK-RELOCS`
- `--input-file=%t.out.txt`
- `--skip-funcs=...`

## Control Flow

The lit pipeline assembles or compiles the source, links an AArch64 executable/shared object, runs `llvm-bolt` with scenario-specific options, and validates BOLT diagnostics or output disassembly with `FileCheck`. The expected path includes negative or warning diagnostics, so failure output is part of the contract.

Within the source itself, control is intentionally small and test-shaped. Named labels/functions create branch targets, call targets, data islands, PLT/GOT/TLS references, unwind regions, or instrumentation hook points. Dummy relocations such as `R_AARCH64_NONE`, explicit `.cfi_*` directives, and padding directives force BOLT into the desired relocation, layout, debug, or control-flow recovery mode.

## Dependencies

This test depends on the AArch64 LLVM backend, BOLT, the lit substitutions used in `RUN:` lines, and any requested platform features listed in `REQUIRES`. It may also depend on linker behavior (`-Wl,-q`, PIE/static/shared mode, section placement, branch-protection flags), DWARF/CFI emission, or generated fdata when those appear in the command lines.

## Integration Points

The file integrates with BOLT's AArch64 disassembler, CFG recovery, relocation scanner, binary emitter, instrumentation runtime hooks, branch relaxation, inliner, debug updater, and ELF writer according to the options in the test. Its `FileCheck` lines act as the integration contract between source-level intent and BOLT's printed CFG, diagnostics, rewritten binary, or object-tool output.

## Risks

The scenario is sensitive to assembler/linker layout, instruction range limits, and exact symbol names. A small source edit can move branch targets, alter relaxation opportunities, hide a constant island, or change whether BOLT treats a function as simple. Negative tests must keep matching the intended error rather than failing earlier due to an unrelated toolchain change.

## Test/Build Signals

Primary signals are successful execution of the embedded lit `RUN:` pipeline and stable `FileCheck` matches. Representative expected checks include:
- CHECK-NOT: BOLT-ERROR
- CHECK-RELOCS: Dynamic section at offset {{.*}} contains {{.*}} entries:
- CHECK-RELOCS: Relocation section '.rela.dyn' at offset {{.*}} contains {{.*}} entries
- CHECK-RELOCS: [[#%x,OFF:]] [[#%x,INFO_DYN:]] R_AARCH64_RELATIVE [[#%x,ADDR:]]
- CHECK-RELOCS-NEXT: [[#OFF + 8]] {{0*}}[[#INFO_DYN]] R_AARCH64_RELATIVE [[#ADDR + 8]]
- CHECK-RELOCS: [[#ADDR]] <unknown>
- CHECK-RELOCS: [[#ADDR + 8]] <unknown>
- CHECK-ENTRIES: Binary Function "main" after building cfg {
- CHECK-ENTRIES: IsMultiEntry: 1
- CHECK-ENTRIES: .Ltmp0 {{.*}}

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
