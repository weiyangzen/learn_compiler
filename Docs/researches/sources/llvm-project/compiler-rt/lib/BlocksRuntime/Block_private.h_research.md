# Research: sources/llvm-project/compiler-rt/lib/BlocksRuntime/Block_private.h

## Purpose

`Block_private.h` declares the private BlocksRuntime layouts, flag constants, compiler helper entry points, class placeholders, and runtime customization hooks used by `runtime.c`.

## Important APIs/Data Structures

Important structures are `Block_descriptor`, `Block_layout`, `Block_byref`, `Block_byref_header`, and obsolete `Block_basic`. Flag enums describe block state and field kinds such as `BLOCK_NEEDS_FREE`, `BLOCK_HAS_COPY_DISPOSE`, `BLOCK_FIELD_IS_OBJECT`, `BLOCK_FIELD_IS_BLOCK`, and `BLOCK_FIELD_IS_BYREF`. Functions include `_Block_object_assign()`, `_Block_object_dispose()`, `Block_size()`, `_Block_use_GC()`, `_Block_use_GC5()`, `_Block_use_RR()`, `_Block_copy_collectable()`, and `_Block_dump()`.

## Control Flow

Compiler-generated block copy/dispose helpers call `_Block_object_assign()` and `_Block_object_dispose()` with field flags. Runtime setup can switch retain/release or garbage-collection callbacks. Block copy/release implementation uses the layout and byref structures declared here.

## Dependencies

The header depends on C boolean support, with an MSVC fallback typedef, and on the runtime-provided exported class placeholder arrays such as `_NSConcreteStackBlock`.

## Integration Points

This is the ABI bridge between Clang's block code generation and the BlocksRuntime implementation. Foundation/Objective-C runtime code can later treat the concrete block arrays as class objects.

## Risks

The layouts and flags are ABI-sensitive. Incorrect field flags from generated helpers can leak, over-release, or fail to copy byref storage. The obsolete layout remains present for compatibility and should not be conflated with the revised layout.

## Test/Build Signals

Build signals include compiling generated block helpers against the header. Runtime signals include correct block and byref copy/dispose behavior, GC/RR callback replacement, class placeholder symbol availability, and `Block_size()` matching descriptor sizes.
