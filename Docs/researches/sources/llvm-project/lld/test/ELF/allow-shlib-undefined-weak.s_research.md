# Research: sources/llvm-project/lld/test/ELF/allow-shlib-undefined-weak.s

## Purpose

`sources/llvm-project/lld/test/ELF/allow-shlib-undefined-weak.s` is an LLVM lld ELF lit test for weak undefined references in shared-library undefined-symbol policy. It drives x86-64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # we don't report that foo is undefined in ref.so when linking <exec>.

## Important APIs and Data Structures

- Lit feature gates: `x86`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `count`.
- Symbol fixtures include `_start`, `foo`, `ref_get_foo`, `wrap_get_foo` plus local labels used by the assembly body.
- `split-file` subfiles: `start.s`, `ref.s`, `wrap.s`, `def.s`.
- Topic-specific data includes `GOT`, `PLT` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test.

## Dependencies

- lit target feature `x86`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `count`
- lld ELF driver

## Integration Points

- Generic ELF symbol resolution, visibility, undefined-symbol policy, dynamic relocation application, and command-line option handling.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `x86` support.
- Contains 11 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Some checks use `count 0` to assert absence of notes, warnings, or output records.
