# Research: sources/llvm-project/libcxxabi/test/catch_class_04.pass.cpp

## Purpose

This test validates exception matching and adjusted handler pointers in a hierarchy with virtual bases and mixed access. It ensures a shared virtual `B` base is catchable when public and that derived subobject handlers still receive correct addresses.

## Important APIs and Data Structures

`C1` publicly virtually derives from `B`; `C2` privately virtually derives from `B`; `A` derives from both and initializes the single virtual `B` with a distinct id. Static counts on `A`, `C1`, `C2`, and `B` track lifetime.

## Control Flow

`f1` throws `A(5)`. `f2` catches `const A&`, validates all subobject ids, and rethrows. `f3` catches the public virtual `B`. Later frames catch `C2` and `C1` in turn while ensuring incorrectly ordered or inaccessible handlers do not fire. `main` catches the final rethrow and checks cleanup.

## Dependencies

The file depends on exception support, virtual base layout, access-aware base matching, and compiler diagnostics suppression for intentionally shadowed handler cases.

## Integration Points

It stresses libcxxabi's class handler matching against virtual base metadata, public/private inheritance flags, and adjusted pointer calculation for both object and base handlers.

## Risks

Virtual base offsets are runtime-layout dependent; stale or misread RTTI flags can produce wrong adjusted pointers. Access rules are easy to over- or under-apply when multiple paths to a virtual base exist.

## Test and Build Signals

The test is unsupported with `no-exceptions`. A passing run catches in the intended sequence, observes ids `5`, `4`, `3`, and `8`, and ends with all class counts at zero.
