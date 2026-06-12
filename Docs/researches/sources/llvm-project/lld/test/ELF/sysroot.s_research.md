# Research: sources/llvm-project/lld/test/ELF/sysroot.s

## Purpose
validates --sysroot search path rewriting. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-p`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `-f`, `-L`, `-l`, `-L=lib`, `-L=%t/lib`, `--sysroot=%t`, `-L=/lib`, `--sysroot`, `-Llib`.
- ELF sections inspected or constructed: `.text`.
- Assembler-defined or checked symbol data includes: `_start`, `_bar`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `UNDEFINED`, `NOLIB`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- package or group inputs to exercise archive extraction and group rescanning rules.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- run negative links to assert diagnostics and reject invalid relocation or option combinations.
- match the inspection output against named `FileCheck` expectations.

Representative command sequence:
```sh
mkdir -p %t/lib
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t/m.o
llvm-mc -filetype=obj -triple=x86_64-unknown-linux \
    %p/Inputs/libsearch-st.s -o %t/st.o
rm -f %t/lib/libls.a
llvm-ar rcs %t/lib/libls.a %t/st.o
not ld.lld -o /dev/null %t/m.o 2>&1 \
    | FileCheck --check-prefix=UNDEFINED %s
not ld.lld -o /dev/null %t/m.o -L/lib -l:libls.a 2>&1 \
    | FileCheck --check-prefix=NOLIB %s
```
Additional `RUN:` lines not repeated here: 8.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`, `mkdir`.
- target triples/features visible in commands: `x86_64-unknown-linux`.
- auxiliary input paths referenced by commands: `%p/Inputs/libsearch-st.s`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- references auxiliary inputs in the command stream: `%p/Inputs/libsearch-st.s`.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- Section layout assertions are brittle by design; adding synthetic sections or changing alignment can shift offsets and program headers.
- Diagnostic wording and relocation range checks are part of the contract because the test matches failure output.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `llvm-ar`, `FileCheck`, `not`, `rm`, `mkdir`
- Lit command count: `18`.
- Check prefixes/signals: `UNDEFINED`, `NOLIB`
- Contains negative test commands using `not`, so failure diagnostics are expected build signals.

Key tokens watched by the test include:
- sections: `.text`.
- symbols/labels: `_start`, `_bar`.
