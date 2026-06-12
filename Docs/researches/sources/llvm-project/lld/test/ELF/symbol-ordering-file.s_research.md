# Research: sources/llvm-project/lld/test/ELF/symbol-ordering-file.s

## Purpose
validates symbol-ordering-file layout control and warnings. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-filetype=obj`, `-triple=x86_64-pc-linux`, `-s`, `-e`, `--symbol-ordering-file`, `--symbol-ordering-file=%t_order.txt`, `--symbol-ordering-file=%t.nonexistent`, `-DMSG=%errc_ENOENT`, `-DFILE=%t.nonexistent`, `--symbol-ordering-file=%t.empty`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `_foo1`, `_foo2`, `_foo3`, `_foo4`, `_foo5`, `_bar1`, `_init1`, `_init2`.
- Assembler directives used as data structures: `.section`, `.byte`, `.section`, `.byte`, `.section`, `.byte`, `.section`, `.byte`, `.section`, `.byte`, `.byte`, `.section`.
- FileCheck prefixes encode expected output contracts: `BEFORE`, `WARN`, `AFTER`, `ERR`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- inspect the linked artifact for headers, sections, symbols, relocations, dynamic tags, bytes, or disassembly.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
llvm-mc -filetype=obj -triple=x86_64-pc-linux %s -o %t.o
ld.lld %t.o -o %t.out
llvm-objdump -s %t.out| FileCheck %s --check-prefix=BEFORE
echo "_foo4  " > %t_order.txt
echo "  _foo3" >> %t_order.txt
echo "_nönascii" >> %t_order.txt
echo "_foo5" >> %t_order.txt
echo -e " _foo2 \t\v\r\f" >> %t_order.txt
echo "# a comment" >> %t_order.txt
echo " " >> %t_order.txt
```
Additional `RUN:` lines not repeated here: 16.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `echo`.
- target triples/features visible in commands: `x86_64-pc-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- integrates with LLVM object inspection tools as the oracle for generated ELF metadata.
- covers target triples: `x86_64-pc-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`, `not`, `echo`
- Lit command count: `26`.
- Check prefixes/signals: `BEFORE`, `WARN`, `AFTER`, `ERR`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.
- Uses disassembly bytes/instructions as a correctness signal.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `_foo1`, `_foo2`, `_foo3`, `_foo4`, `_foo5`, `_bar1`, `_init1`, `_init2`.
