# Research: sources/llvm-project/lld/test/ELF/x86-64-static-tls-model.s

## Purpose
- Regression coverage for static TLS model code generation constraints with linker options `-shared`, `-pie`. The file drives LLVM test tools and asserts the resulting ELF artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`.
- Linker options under test include: `-shared`, `-pie`.
- Source-level symbols/directives include: `.globl var`, `var`.
- Section or segment structures referenced include: `.section ".tdata", "awT", @progbits`, `.tdata`.
- Relocation names asserted or exercised include: `R_X86_64_GOTTPOFF`.
- FileCheck assertion families include: `CHECK`, `EXE`, `EXE-NOT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.o` | `ld.lld %t.o -o %t.so -shared` | `llvm-readobj --dynamic-table %t.so | FileCheck %s` | `ld.lld %t.o -o %t -pie` | ...

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld ELF test harness, x86/x86-64 assembly support where gated, and LLVM object inspection tools available through lit substitutions.

## Integration Points
- Integrates with lld/ELF code paths for relocation scanning, synthetic section construction, dynamic relocation emission, PLT/GOT layout, TLS relaxation, linker scripts, or `-z` option policy according to the scenario.
- The checks connect assembler-level relocations and symbols to externally visible ELF sections, headers, diagnostics, and disassembly.

## Risks
- TLS relaxations are ABI-sensitive; choosing the wrong model or relocation can link successfully but fail at runtime.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `EXE`, `EXE-NOT`.
- Relocation-sensitive signal includes: `R_X86_64_GOTTPOFF`.
