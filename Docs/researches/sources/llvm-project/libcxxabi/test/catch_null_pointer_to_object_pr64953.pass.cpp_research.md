# Research: sources/llvm-project/libcxxabi/test/catch_null_pointer_to_object_pr64953.pass.cpp

## Purpose

This regression test targets LLVM issue PR64953. It verifies that null object pointers caught through base pointer handlers still obey public, unambiguous base conversion rules, and that valid null catches are distinguished from ambiguous, private, and protected paths.

## Important APIs and Data Structures

The file defines several inheritance shapes: public derived classes, private/protected bases, virtual-base combinations, ambiguous multiple inheritance, no-public-base cases, and catchable public-base cases. Template helpers `assert_catches`, `assert_cannot_catch`, and `assert_catches_bp` encode expected catch behavior.

## Control Flow

`f1` checks null pointer-to-object catches for catchable hierarchies. `f2` checks that null pointers through ambiguous or inaccessible hierarchies fall to catch-all. `f3` throws real allocated objects and verifies that caught base pointers are adjusted to `static_cast<T>(o)`.

## Dependencies

The test requires exceptions, RTTI metadata for pointer-to-object exception matching, public/private/protected inheritance flags, and the libcxxabi fix available in built libraries from LLVM 18 onward.

## Integration Points

It directly exercises libcxxabi's ABI 15.3 pointer handler matching rule for standard pointer conversions and qualification conversions, with special focus on null source pointers.

## Risks

Null pointers have no object address to adjust, so the runtime must decide matchability from type metadata alone. Treating null pointers as universally catchable by base pointers would violate access and ambiguity rules.

## Test and Build Signals

Lit disables it without exceptions and marks built libraries before LLVM 18 as XFAIL. Passing requires `f1`, `f2`, and `f3` to complete with valid catches only and with real-object adjusted pointers matching `static_cast`.
