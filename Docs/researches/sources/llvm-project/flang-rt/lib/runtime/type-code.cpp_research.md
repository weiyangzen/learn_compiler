# Research: sources/llvm-project/flang-rt/lib/runtime/type-code.cpp

## Purpose

`type-code.cpp` maps between Flang runtime type categories/kinds and ISO C descriptor `CFI_type_*` raw type codes. It is the central conversion point for runtime descriptor type interpretation.

## Important APIs/Data Structures

- `TypeCode::TypeCode(TypeCategory f, int kind)` constructs a raw CFI type code from a Fortran category and kind.
- `TypeCode::GetCategoryAndKind()` decodes a raw CFI type code back into `TypeCategory` and kind.
- Supported categories include integer, unsigned, real, complex, character, logical, and derived.
- The raw codes include standard CFI aliases such as fixed-width integers, C integer aliases, real/complex floating kinds, C pointers, and character kinds.

## Control Flow

The constructor switches on `TypeCategory`, then on kind, and assigns the matching `CFI_type_*` constant. Unsupported kind/category combinations leave the raw value unchanged from its default construction state.

`GetCategoryAndKind` switches on the raw CFI code and returns an optional pair. Known codes map to the closest Fortran category/kind interpretation; unknown raw codes return `common::nullopt`.

## Dependencies

- `flang-rt/runtime/type-code.h` defines `TypeCode`, `TypeCategory`, and the CFI type constants through ISO binding support.
- Standard integer type sizes from `<cstdint>` and related headers are used indirectly by the header for size-based kind mapping.
- The file is wrapped in offload API macros for host/device availability.

## Integration Points

- Descriptor establishment and validation use `TypeCode` to encode and decode runtime element types.
- Intrinsics dispatch on `GetCategoryAndKind()` to choose kind-specific operations.
- ISO C binding descriptor interop depends on raw `CFI_type_*` compatibility.
- Derived-type descriptors use `CFI_type_struct` with category `Derived` and kind zero.

## Risks

- Unsupported constructor inputs do not emit diagnostics in this file; callers must validate resulting type codes when needed.
- Some CFI aliases map by C type size, which can vary by platform.
- `CFI_type_long_double` maps to real kind 16 even on platforms where long double is not IEEE quad.
- Logical kind mapping uses integer-least CFI codes for larger logical kinds, so it depends on runtime conventions shared with descriptor code.

## Test/Build Signals

- Round-trip tests should cover every supported category/kind constructor case and every decoded CFI code.
- Platform tests should check size-based mappings for `long`, `size_t`, `intptr_t`, and `long double`.
- Unknown raw type codes should return `nullopt`.
- Extended integer and floating type constants should be tested only when supported by the build configuration.
