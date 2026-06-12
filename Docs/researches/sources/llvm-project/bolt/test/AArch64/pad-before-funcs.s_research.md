# Research: sources/llvm-project/bolt/test/AArch64/pad-before-funcs.s

## Purpose

`pad-before-funcs.s` is an AArch64 assembly lit test that test checks that --pad-before-funcs is working as expected. It should be able to introduce a configurable offset for the _start symbol. It should reject requests which don't obey the code alignment requirement. Tests check inserting padding before _start; and additionally a test where. It constrains BOLT's AArch64 behavior using a compact source program plus tool-output checks.

## Important APIs/Data Structures

Important labels, directives, instructions, and relocation markers include:
- `_start`
- `_subsequent`
- `ret`
- `R_AARCH64_NONE`

The test harness directives are also part of the data model:
- `no local REQUIRES/UNSUPPORTED/XFAIL directive`
- `llvm-mc`
- `clang`
- `llvm-bolt`
- `FileCheck`
- `not`
- `llvm-objdump`
- `--pad-before-funcs`
- `--image-base=0x3000,--section-start=.text=0x4000`
- `--pad-funcs-before=_start:0`
- `--pad-funcs-before=_start:4`
- `--pad-funcs-before=_start:8`
- `--pad-funcs=_start:4`
- `--pad-funcs=_start:8`
- `--pad-funcs-before=_start:1`
- `--check-prefix=CHECK-BAD-ALIGN`
- `--section=.text`
- `--disassemble`
- `--check-prefix=CHECK-0`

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
- CHECK-BAD-ALIGN: user-requested 1 padding bytes before function _start(*2) is not a multiple of the minimum function alignment (4).
- CHECK-0: 0000000000400000 <_start>
- CHECK-4: 0000000000400004 <_start>
- CHECK-4-4: 0000000000400004 <_start>
- CHECK-8: 0000000000400008 <_start>
- CHECK-0: 0000000000400004 <_subsequent>
- CHECK-4: 0000000000400008 <_subsequent>
- CHECK-4-4: 000000000040000c <_subsequent>
- CHECK-4-8: 0000000000400010 <_subsequent>
- CHECK-8: 000000000040000c <_subsequent>

A broader build signal is that the test is only scheduled when the AArch64 target and any platform/runtime requirements are available.
