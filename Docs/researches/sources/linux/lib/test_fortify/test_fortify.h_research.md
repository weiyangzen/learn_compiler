# Research: sources/linux/lib/test_fortify/test_fortify.h

## Purpose
- Provides the common translation-unit harness included by all fortify overflow cases. It declares fixed-size buffers, an embedded struct field, source literals, and `do_fortify_tests()` so each case only needs to define the unsafe `TEST` expression.

## Important APIs/Data Structures
- `__BUF_SMALL` and `__BUF_LARGE` define 16-byte and 32-byte test object sizes.
- `struct fortify_object` contains `int a`, `char buf[__BUF_SMALL]`, and `int c` to distinguish whole-object bounds from field bounds.
- `LITERAL_SMALL`, `LITERAL_LARGE`, `small_src`, `large_src`, `small`, `large`, `instance`, and `size` are shared operands for memory and string APIs.
- `do_fortify_tests()` initializes shared objects and expands the per-file `TEST` macro.

## Control Flow
- Each fortify case includes this header after defining `TEST`.
- `do_fortify_tests()` resets the struct and buffers with known byte patterns before evaluating the unsafe operation.
- The compiler sees complete object sizes in one translation unit, which is necessary for fortify object-size checks.

## Dependencies
- Includes kernel headers for printk, slab allocation declarations, and string/memory helpers.
- Requires the including C file to define `TEST`; otherwise the function body will not compile.

## Integration Points
- Centralizes operands so all cases test the same size relationships and filenames can focus on expected checker symbols.
- Works with `test_fortify.sh`, which builds each including source independently.

## Risks
- The header defines storage, not just declarations, so it is intended for single-case translation units only.
- Changing buffer sizes or struct layout changes the meaning of every fortify case in the directory.

## Test/Build Signals
- Build signal is each including fortify case reaching the intended compiler fortify diagnostic or unresolved checker symbol.
- There is no runtime signal; this is purely a compile-time harness.
