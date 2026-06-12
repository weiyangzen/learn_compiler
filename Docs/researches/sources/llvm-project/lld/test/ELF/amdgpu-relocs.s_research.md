# Research: sources/llvm-project/lld/test/ELF/amdgpu-relocs.s

## Purpose

`sources/llvm-project/lld/test/ELF/amdgpu-relocs.s` is an LLVM lld ELF lit test for AMDGPU relocation coverage. It drives AMDGPU ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: # ABS64 and RELATIVE64 relocs do not cause --check-dynamic-relocations errors; The relocation for local_var{0, 1, 2} and var should be resolved by the; linker.

## Important APIs and Data Structures

- Lit feature gates: `amdgpu`.
- Command surface: `llvm-mc`, `ld.lld`, `llvm-readobj`, `FileCheck`, `llvm-nm`, `llvm-readelf`.
- Relocation names asserted or emitted in the test include `R_AMDGPU_ABS32`, `R_AMDGPU_ABS64`, `R_AMDGPU_RELATIVE64`, `R_AMDGPU_REL64`.
- Symbol fixtures include `common_var0`, `common_var1`, `common_var2`, `global_var0`, `global_var1`, `weak_var0`, `weak_var1`, `weak_var2`, `weakref_var0`, `weakref_var1` plus local labels used by the assembly body.
- Section fixtures exercise `nonalloc`.
- FileCheck prefixes used for expected output include `NM`, `HEX`, `R_AMDGPU_ABS32`, `R_AMDGPU_ABS64`, `R_AMDGPU_RELATIVE64`, `R_AMDGPU_REL64`, `CHECK`, `CHECK-NEXT`, `HEX-NEXT`.
- Topic-specific data includes `GOT`, `ABS32`, `ABS64`, `RELATIVE` markers, relocation modifiers, note bits, or output labels.

## Control Flow

It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `amdgpu`
- `llvm-mc`
- `ld.lld`
- `llvm-readobj`
- `FileCheck`
- `llvm-nm`
- `llvm-readelf`
- lld ELF driver

## Integration Points

- AMDGPU ELF target handling for e_flags, ABI notes, globals, relocations, and target IDs.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Object-format readers expose sections, notes, symbols, relocations, dynamic tags, and program headers used as assertions.

## Risks

- Relocation addends, overflow checks, sign extension, and page/low-bit splitting are sensitive to address-layout changes.
- AMDGPU metadata and relocation encodings are target-specific; generic ELF refactors can accidentally change note, flag, or relocation emission.

## Test and Build Signals

- Runs only when lit reports `amdgpu` support.
- Contains 6 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Readobj/readelf output is a build signal for section headers, symbol bindings, notes, dynamic tags, and relocation tables.
- `llvm-nm` checks symbol export/locality side effects.
