# Research: sources/llvm-project/lld/test/ELF/reproduce.s

## Purpose
validates LLD reproduction archive generation and response-file rewriting. The file is a lit assembly test; its source-level contract is the combination of temporary object construction, LLD invocations, and embedded checks in this same file.

## Important APIs and Data Structures
- LLD command-line options exercised: `-rf`, `-p`, `-filetype=obj`, `-triple=x86_64-unknown-linux`, `--hash-style=gnu`, `-shared`, `--as-needed`, `--reproduce`, `-L`, `-Lfile`, `-Tfile2`, `-dT` and 16 more.
- Assembler-defined or checked symbol data includes: `_start`.
- Assembler directives used as data structures: `.globl`.
- FileCheck prefixes encode expected output contracts: `RSP1`, `VERSION`, `RSP3`, `CHECK`, `CHECK-NEXT`, `RSP4`.

## Control Flow
- assemble one or more temporary ELF objects from this source, often with architecture-specific triples or attributes.
- link the temporary objects with selected LLD modes such as executable, shared, relocatable, PIE, or static output.
- match the inspection output against named `FileCheck` expectations.
- open reproduction archives and compare archived response data or copied inputs.

Representative command sequence:
```sh
rm -rf %t.dir
mkdir -p %t.dir/build1
llvm-mc -filetype=obj -triple=x86_64-unknown-linux %s -o %t.dir/build1/foo.o
cd %t.dir
ld.lld --hash-style=gnu build1/foo.o -o bar -shared --as-needed --reproduce repro1.tar
tar xOf repro1.tar repro1/%:t.dir/build1/foo.o > build1-foo.o
cmp build1/foo.o build1-foo.o
tar xf repro1.tar repro1/response.txt repro1/version.txt
FileCheck %s --check-prefix=RSP1 < repro1/response.txt
FileCheck %s --check-prefix=VERSION < repro1/version.txt
```
Additional `RUN:` lines not repeated here: 29.

## Dependencies
- lit feature requirements: `x86`.
- tools invoked: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `cmp`, `rm`, `mkdir`, `echo`, `env`.
- target triples/features visible in commands: `x86_64-unknown-linux`.

## Integration Points
- integrates with the ELF LLD driver and its option parser through the file-local `ld.lld` invocations.
- integrates with LLVM MC for assembly parsing, object emission, relocation creation, and architecture feature flags.
- covers target triples: `x86_64-unknown-linux`.

## Risks
- Dynamic linking tests depend on the exact boundary between regular definitions, DSO definitions, preemptible symbols, and exported dynamic symbols.
- Reproducer tests are path-sensitive and must preserve quoting, chroot rewriting, response ordering, and archive membership across platforms.

## Test and Build Signals
- `REQUIRES`: `x86`
- Required tools seen in commands: `llvm-mc`, `ld.lld`, `FileCheck`, `tar`, `cmp`, `rm`, `mkdir`, `echo`, `env`
- Lit command count: `39`.
- Check prefixes/signals: `RSP1`, `VERSION`, `RSP3`, `CHECK`, `CHECK-NEXT`, `RSP4`
- Uses byte-for-byte comparison as a correctness signal.

Key tokens watched by the test include:
- symbols/labels: `_start`.
