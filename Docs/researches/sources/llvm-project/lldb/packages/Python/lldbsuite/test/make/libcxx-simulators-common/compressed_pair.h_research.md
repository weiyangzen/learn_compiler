# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/make/libcxx-simulators-common/compressed_pair.h

## Purpose

`compressed_pair.h` simulates several historical libc++ `__compressed_pair` layouts for LLDB data-formatter tests. It lets tests compile controlled layout variants without depending on the host libc++ header implementation.

## Important APIs and Data Structures

- The required `COMPRESSED_PAIR_REV` macro selects the layout revision.
- Minimal type traits in `std::__lldb` include `integral_constant`, `remove_reference_t`, `forward`, `is_empty`, `is_final`, and `is_reference`.
- `_LLDB_NO_UNIQUE_ADDRESS` abstracts either `[[msvc::no_unique_address]]` or `[[__no_unique_address__]]`.
- `__compressed_pair_padding` and `__datasizeof_v` model padding-sensitive revisions.
- `_LLDB_COMPRESSED_PAIR` and `_LLDB_COMPRESSED_TRIPLE` macros emit member layouts for revisions 1 through 4; revision 0 provides a small `__compressed_pair` class.

## Control Flow

The preprocessor chooses one implementation branch based on `COMPRESSED_PAIR_REV`. Revision 0 builds an EBO-style class with element wrappers and `first()`. Revisions 1 and 2 emit aligned members plus padding members. Revision 3 wraps those members in an anonymous struct. Revision 4 emits only `no_unique_address` fields without explicit padding.

## Dependencies

The file intentionally avoids standard-library headers and depends on compiler builtins such as `__remove_reference_t`, `__is_empty`, `__is_final`, `__is_reference`, `__builtin_offsetof`, and attribute support checks.

## Integration Points

It integrates with LLDB libc++ simulator tests that need stable debug-info layouts across different libc++ revisions. The namespace `std::__lldb` avoids colliding directly with the real library while preserving names recognizable to test formatters.

## Risks

The header is tightly coupled to compiler extension support and to libc++ layout history. Missing `COMPRESSED_PAIR_REV`, unsupported attributes, or compiler differences in builtins can change layout or fail compilation. Because this is a simulator, it may drift from real libc++ behavior if layout changes are not reflected here.

## Test/Build Signals

Build signals are compile success for each selected `COMPRESSED_PAIR_REV` and debug-info inspection showing expected member layout, padding, and empty-base/no-unique-address behavior. Formatter tests should observe the intended synthetic pair/triple contents.
