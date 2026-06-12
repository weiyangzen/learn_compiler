# Research: sources/llvm-project/bolt/test/X86/Inputs/plt-got-sec.yaml

## Purpose
This YAML object fixture describes an x86-64 ELF executable containing a `.plt.got` section. It is used to test BOLT's ability to read, classify, and preserve PLT/GOT-related sections during binary rewriting.

## Important APIs/Data Structures
The file is a `yaml2obj`-style `!ELF` document with `ELFCLASS64`, `ET_EXEC`, dynamic symbols, program headers, and many sections. Important sections include `.dynsym`, `.dynstr`, `.rela.dyn`, `.rela.plt`, `.plt`, `.plt.got`, `.text`, `.got`, and `.got.plt`. Symbols include `main`, `foo`, `_start`, `puts`, `__libc_start_main`, and GOT/PLT marker symbols.

## Control Flow
Control flow is encoded as section bytes rather than assembly. The executable entry is `_start`-like startup code that reaches `main`; calls to imported functions flow through PLT/GOT stubs and relocation entries. BOLT's processing flow reads the YAML-produced ELF, discovers functions, then separates executable code from PLT and GOT helper code.

## Dependencies
The fixture depends on LLVM `yaml2obj` support for ELF, x86-64 relocation semantics, dynamic linking metadata, and BOLT's ELF reader. It models glibc-linked symbols such as `puts` and `__libc_start_main`.

## Integration Points
This input integrates with BOLT PLT section classification, dynamic relocation parsing, symbol-table handling, and preservation of non-primary executable sections. The `.plt.got` section is the differentiating integration point from the nearby `.plt.sec` fixture.

## Risks
Misclassifying `.plt.got` as normal function text could cause BOLT to rewrite resolver stubs incorrectly. Dropping or moving GOT/PLT relocations can break imported calls even when `main` itself rewrites correctly.

## Test/Build Signals
Signals include `yaml2obj` successfully producing an ELF file, BOLT recognizing `.plt.got` and related relocation sections, and rewritten output retaining valid dynamic symbols and imported-call stubs.
