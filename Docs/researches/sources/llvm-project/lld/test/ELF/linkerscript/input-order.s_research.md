# Research: sources/llvm-project/lld/test/ELF/linkerscript/input-order.s

## Purpose
This report covers only `sources/llvm-project/lld/test/ELF/linkerscript/input-order.s`. The file provides LLD ELF linker-script parsing, symbol evaluation, and layout behavior. Its role is defined by its source-local assembly/YAML records plus any lit `RUN:` and check directives; no broader project files were used for this report.

## Important APIs/Data Structures
- Test tools and lit interfaces: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- ELF sections or YAML records visible here: `.bar.1`, `.foo.1`, `.bar.2`, `.foo.2`.
- Symbols, labels, and externally named data: `_start`, `bar1`, `foo1`, `bar2`, `foo2`.
- Assembly or script constructs: `.global`, `.section`, `.long`, `SECTIONS`.
- Relocation or architecture-specific data: relocations none visible in this source file; architectures `x86_64`.

## Control Flow
The lit control flow has 7 `RUN:` command(s). It creates temporary objects or scripts, invokes the listed LLVM/LLD tools, and validates the result with FileCheck or expected command failure. Representative steps: `llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t`; `echo "SECTIONS { . = 0x1000; .foo : {*(.foo.*) *(.bar.*)  } }" > %t.script`; `ld.lld -o %t1 --script %t.script %t`; `llvm-objdump --section=.foo -s %t1 | FileCheck --check-prefix=SCRIPT_ORDER %s`.

## Dependencies
- LLVM lit substitutions and tools: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- LLD ELF linker-script parser, expression evaluator, and section/segment layout code.
- ELF section model for `.bar.1`, `.foo.1`, `.bar.2`, `.foo.2`.
- target backend conventions for x86_64.
- lit constraints: REQUIRES: x86.

## Integration Points
- Linker-script integration: the test connects script parsing with ELF output section placement, symbol assignment, and inspection tools.
- RUN pipeline integration uses 7 command(s) and temporary `%t` outputs.

## Risks
- Script tests are sensitive to orphan-section policy, address alignment, default segment construction, and symbol evaluation timing.
- Target relocation encodings can change when backend ABI rules or assembler syntax handling changes.

## Test/Build Signals
- Source size: 38 line(s).
- Direct lit RUN lines: 7.
- Check/diagnostic directives: 0.
- Declared lit gates: REQUIRES: x86.
- Validate through the LLVM lit test named by this source path.
