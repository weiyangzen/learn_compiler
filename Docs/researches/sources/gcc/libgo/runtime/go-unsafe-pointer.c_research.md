# Research: sources/gcc/libgo/runtime/go-unsafe-pointer.c

## Purpose
This file materializes runtime type metadata for `unsafe.Pointer` and `*unsafe.Pointer`. Because the `unsafe` package is compiler-defined rather than compiled from ordinary Go source, libgo needs a hand-written C definition of its reflection descriptors.

## Important APIs/data structures
- `const struct _type unsafe_Pointer` exported as `unsafe.Pointer..d`.
- `const struct ptrtype pointer_unsafe_Pointer` exported as `unsafe.Pointer..p`.
- `unsafe_Pointer_gc[]` and `pointer_unsafe_Pointer_gc[]`: GC metadata bytes.
- Reflection strings `unsafe.Pointer` and `*unsafe.Pointer`.
- `runtime_pointerequal_descriptor`: equality function descriptor used in type metadata.
- Local `struct field_align` is a layout trick to derive field alignment.

## Control flow
There is no runtime control flow beyond static initialization. The file declares canonical descriptor objects with size, pointer data size, hash, alignment, kind bits, equality function, GC data, and reflection strings. The pointer descriptor nests a full `_type` header plus `elem = &unsafe_Pointer`.

## Dependencies
- `runtime.h` for `_type`, `ptrtype`, `String`, `FuncVal`, type flags, and symbol prefix macros.
- ABI expectations of libgo reflection/type metadata layout.

## Integration points
- Used by reflection, interface conversion, GC metadata lookup, and any generated code that needs the type symbol for `unsafe.Pointer`.
- The `*unsafe.Pointer` descriptor satisfies external references from packages that manipulate pointers to the unsafe type.

## Risks
- Every field is ABI-sensitive; mismatches with the Go compiler’s expected type layout would corrupt reflection or interface semantics.
- Hard-coded hash values and kind bits must stay synchronized with compiler/runtime conventions.

## Test/build signals
- Purely data-definition code; success is mostly build/link correctness and runtime reflection behavior.
- The exported asm symbol names show these descriptors are referenced directly by generated Go code.
