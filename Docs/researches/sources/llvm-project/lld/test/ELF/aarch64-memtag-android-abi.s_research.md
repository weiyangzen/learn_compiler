# Research: sources/llvm-project/lld/test/ELF/aarch64-memtag-android-abi.s

## Purpose

`sources/llvm-project/lld/test/ELF/aarch64-memtag-android-abi.s` is an LLVM lld ELF lit test for AArch64 Android memory-tagging ABI dynamic tags. It drives AArch64 ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # the layout of the ELF note. This test ensures that backwards compatibility is; # maintained, i.e. new versions of the linker will still produce binaries that.

## Important APIs and Data Structures

- Lit feature gates: `aarch64`.
- Command surface: `llvm-mc`, `ld.lld`, `not`, `llvm-readelf`, `FileCheck`.
- Symbol fixtures include `_start` plus local labels used by the assembly body.
- FileCheck prefixes used for expected output include `CHECK`, `HEAP`, `NOSTACK`, `ASYNC`, `SYNC`, `NOHEAP`, `STACK`, `MISSING-MODE`, `MISSING-MODE-SAME`, `ASYNC-NEXT`.
- Topic-specific data includes `memtag`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Negative paths are wrapped in `not` and checked for exact diagnostics rather than producing a usable output file. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `aarch64`
- `llvm-mc`
- `ld.lld`
- `not`
- `llvm-readelf`
- `FileCheck`
- lld ELF driver

## Integration Points

- AArch64 target backend relocation writer, thunk planner, PLT/GOT/TLS layout, and target-specific diagnostic code.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- The test is intentionally small, so it protects a narrow linker contract and may not cover neighboring encodings or all layout permutations.

## Test and Build Signals

- Runs only when lit reports `aarch64` support.
- Contains 28 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Expected-failure invocations must fail for the checked reason and avoid extra unchecked diagnostics.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
