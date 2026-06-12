# Research: sources/llvm-project/lld/test/MachO/compact-unwind-sym-relocs.s

## Purpose
- Regression coverage for compact unwind symbol relocations with linker options `-dylib`, `-lc++`. The file drives LLVM test tools and asserts the resulting Mach-O artifact, diagnostic, or disassembly with FileCheck.

## Important APIs/Data Structures
- Test driver tools: `yaml2obj`, `%lld`, `llvm-objdump`, `FileCheck`.
- Linker options under test include: `-dylib`, `-lc++`.
- Source-level symbols/directives include: `FileHeader`, `LoadCommands`, `Sections`, `relocations`, `LinkEditData`, `NameList`, `StringTable`.
- Section or segment structures referenced include: `__TEXT,__gcc_except_tab`, `__TEXT,__text`, `.text`.
- FileCheck assertion families include: `CHECK`, `CHECK-DAG`, `CHECK-NEXT`.

## Control Flow
- Build temporary inputs from this source and any inline or `%p/Inputs` fixtures.
- Invoke the linker with the specific flags being regressed.
- Inspect the output using LLVM readers/disassemblers or capture expected diagnostics.
- Representative RUN sequence: `rm -rf %t; mkdir -p %t` | `yaml2obj %s -o %t/foo.o` | `%lld -dylib -lc++ %t/foo.o -o %t/foo` | `llvm-objdump --macho --syms --unwind-info %t/foo | FileCheck %s`.

## Dependencies
- Lit feature gates: `# REQUIRES: x86`.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Exact offsets, instruction spellings, section order, or encoded bytes may be intentionally fixed; unrelated layout changes can require precise check updates.
- Compact-unwind encodings must stay compatible with Apple unwinder expectations and personality/LSDA relocation rules.

## Test/Build Signals
- A passing lit run means all RUN commands exit successfully and all FileCheck prefixes match their inspected output.
- Assertion prefixes to watch: `CHECK`, `CHECK-DAG`, `CHECK-NEXT`.
