# Research: sources/llvm-project/lld/MachO/Layout.h

## Purpose
`Layout.h` provides preprocessor helpers for generating layout classes that compute field offsets and total sizes for structures whose pointer fields vary between 32-bit and 64-bit Mach-O targets. It is a small metaprogramming utility for serializing architecture-dependent runtime metadata.

## Important APIs/Data Structures
The primary API is the `CREATE_LAYOUT_CLASS(className, FOR_EACH_FIELD)` macro. It expands to a `classNameLayout` struct with one `<field>Offset` member per field and a `totalSize`. Internal helper macros are `_OFFSET_FOR_FIELD`, `_INIT_OFFSET`, and `_LAYOUT_ENTRY`. The generated class has an `init<Ptr>()` template and an internal `Layout<Ptr>` structure whose fields match the provided field list.

## Control Flow
Users define a `FOR_EACH_*_FIELD(DO)` macro that lists fields as `(type, name)` pairs, then invoke `CREATE_LAYOUT_CLASS`. The generated constructor checks `wordSize`: `8` selects `uint64_t` pointer layout, otherwise it asserts `4` and selects `uint32_t`. `offsetof` computes all offsets, and `sizeof(Layout<Ptr>)` computes the serialized record size.

## Dependencies
The file assumes `offsetof`, `assert`, `uint32_t`, and fixed-width integer types are available from including translation units. It is deliberately header-only and macro-only, with no namespace.

## Integration Points
Objective-C metadata generation in this group includes `Layout.h`, and similar consumers can use it to build word-size-dependent metadata records without duplicating offset constants. The produced offsets are used when reading or writing raw Mach-O/Objective-C structures whose ABI layout differs only by pointer width.

## Risks
Macro expansion has no namespace isolation and can collide if helper macro names are redefined. The `type` token in field lists can be `Ptr`, allowing pointer-width substitution, but misuse can silently produce wrong layouts. Generated structure packing follows the host compiler's C++ layout rules, so it must match the intended ABI assumptions. The constructor asserts only 4 or 8 byte words and does not recover from invalid sizes.

## Test/Build Signals
Build failures will catch malformed field-list macros. Behavioral tests should compare generated offsets and sizes against expected Objective-C/Mach-O ABI layouts for both 32-bit and 64-bit modes. No build or tests were run for this research report.
