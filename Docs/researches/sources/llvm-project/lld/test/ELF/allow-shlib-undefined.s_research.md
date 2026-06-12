# Research: sources/llvm-project/lld/test/ELF/allow-shlib-undefined.s

## Purpose

`sources/llvm-project/lld/test/ELF/allow-shlib-undefined.s` is an LLVM lld ELF lit test for shared-library undefined-symbol policy. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # Executable linking defaults to --no-allow-shlib-undefined; # -shared linking defaults to --allow-shlib-undefined; # Perform checking even if an unresolved symbol is first seen in a regular object file; # Check that the error is reported for each shared library where the symbol.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `not`, `FileCheck`.
- Symbol fixtures include `_start`, `x1`, `shared`, `x2` plus local labels used by the assembly body.
- `split-file` subfiles: `main.s`, `ref.s`, `def.s`, `def-hidden.s`, `a.s`, `empty.s`, `local.ver`.
- FileCheck prefixes used for expected output include `WARN`, `CHECK2`, `NONEXPORTED`, `CHECK-NOT`, `CHECK`, `CHECK-NEXT`, `CHECK2-NOT`, `CHECK2-NEXT`, `WARN-NEXT`, `NONEXPORTED-NOT`.
- Topic-specific data includes `GOT`, `PLT` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file.

## Dependencies

- lit target feature `x86`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `not`
- `FileCheck`
- lld ELF driver

## Integration Points

- Generic ELF symbol resolution, visibility, undefined-symbol policy, dynamic relocation application, and command-line option handling.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 27 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
