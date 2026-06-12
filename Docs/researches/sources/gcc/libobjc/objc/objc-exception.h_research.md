# Research: sources/gcc/libobjc/objc/objc-exception.h

## Purpose
`objc/objc-exception.h` declares the public native-exception API for the GNU Objective-C runtime. It documents how compiler-generated `@throw` statements enter the runtime and which customization hooks advanced users can replace.

## Important APIs/Data Structures
The main exported APIs are `objc_exception_throw`, `objc_setExceptionMatcher`, and `objc_setUncaughtExceptionHandler`. The key callback types are `objc_exception_matcher` and `objc_uncaught_exception_handler`, which respectively control catch matching and uncaught-exception handling.

## Control Flow
The documented flow is that `@throw` compiles to `objc_exception_throw(exception)`, which initiates unwinding and searches for a matching `@catch`. Matching defaults to class/subclass checks but can be replaced by `objc_setExceptionMatcher`; if no handler catches the exception, the runtime calls the installed uncaught handler, if any, before aborting.

## Dependencies
This header depends on `objc.h` for `id` and `Class` and on `objc-decls.h` for symbol export markup. Its semantics are implemented by `exception.c`, which additionally depends on the system unwinder.

## Integration Points
`exception.c` is the implementation counterpart for every API declared here. Higher-level libraries can install custom matcher and uncaught-handler hooks through this header, but the comments make clear that these hooks are primarily intended for foundation-level integration rather than ordinary application code.

## Risks
The header explicitly notes that the customization hooks are not thread-safe to mutate after threads start, so late reconfiguration can race with ongoing exception delivery. Compatibility gaps with Apple-specific exception helper APIs are also called out, meaning portable code cannot assume those extra hooks exist here.

## Test/Build Signals
A valid build exports the declared symbols and allows compiler-generated exception code to link. Runtime success means thrown objects match the right catch clauses, custom matchers/handlers are honored when installed early, and uncaught exceptions still terminate rather than falling through.
