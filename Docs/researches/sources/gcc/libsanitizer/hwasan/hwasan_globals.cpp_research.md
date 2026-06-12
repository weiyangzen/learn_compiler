# Research: sources/gcc/libsanitizer/hwasan/hwasan_globals.cpp

## Purpose
This file parses ELF note metadata describing instrumented globals and returns the list of tagged globals associated with a loaded object. It also validates that the object was loaded in a code-model-compatible range.

## Important APIs/Data Structures
Important structures are `hwasan_global_note` and the externally visible `hwasan_global` from the header. The main API is `ArrayRef<const hwasan_global> HwasanGlobalsFor(ElfW(Addr) base, const ElfW(Phdr) *phdr, ElfW(Half) phnum)`. Internal helper `CheckCodeModel` enforces maximum library size and load-address constraints.

## Control Flow
The function walks program headers looking for `PT_NOTE`, then scans note entries until it finds an `LLVM` note of type `NT_LLVM_HWASAN_GLOBALS`. It interprets relative offsets in the note to derive the begin/end of the global descriptor array, optionally validates the code model if the array is non-empty, and returns an `ArrayRef` over those descriptors. If no note is found, it returns an empty array.

## Dependencies
It depends on ELF program-header structures, `hwasan_globals.h`, and `sanitizer_common` helpers like `RoundUpTo`, `internal_strcmp`, `Report`, and `Die`.

## Integration Points
`hwasan.cpp` calls `HwasanGlobalsFor` during initial global tagging and again from `__hwasan_library_loaded`. The compiler/linker must emit the expected LLVM note format for this parser to work.

## Risks
This is tightly coupled to the compiler-generated ELF note format and the runtime code-model assumptions. Incorrect note layout or a DSO loaded outside the expected address range causes fatal termination.

## Test/Build Signals
The explicit fatal checks for library size and address range are strong runtime signals. Presence of the `NT_LLVM_HWASAN_GLOBALS` note in instrumented DSOs is the build-side signal.
