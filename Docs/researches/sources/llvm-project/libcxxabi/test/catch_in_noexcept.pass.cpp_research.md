# Research: sources/llvm-project/libcxxabi/test/catch_in_noexcept.pass.cpp

## Purpose

This test verifies that a `noexcept` function can contain and handle its own throw. The generated exception handling table must allow unwinding to the local catch instead of marking the function as unable to unwind.

## Important APIs and Data Structures

The file defines empty `struct A` and `void f1() noexcept`. The function has an internal `try` block that throws `A` and a catch-all that returns normally.

## Control Flow

`main` calls `f1`. Inside `f1`, a local `A` is thrown, the following assertion is unreachable, and `catch (...)` handles the exception and returns. The final assertion after the try/catch is also unreachable on success.

## Dependencies

The test requires C++11 or later `noexcept`, exception support, and backend emission of usable EH metadata for throws that are caught inside a noexcept function.

## Integration Points

It validates the interaction between libcxxabi unwinding and compiler-generated EH tables for noexcept functions. It is a runtime signal for correct distinction between escaping exceptions and locally handled exceptions.

## Risks

If the compiler marks the noexcept frame as `cantunwind`, the local handler cannot be found and termination or unwind failure can occur. If libcxxabi mishandles the catch-all, the function will not return cleanly.

## Test and Build Signals

Lit excludes C++03 and `no-exceptions`. A pass is simply `f1` returning to `main` without termination or failed assertions.
