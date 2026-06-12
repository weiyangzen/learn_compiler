# Research: sources/gcc/libstdc++-v3/include/backward/auto_ptr.h

## Purpose
`backward/auto_ptr.h` preserves the legacy `std::auto_ptr` API for backward compatibility while marking it deprecated and wiring it into newer smart-pointer internals where needed. It exists so libstdc++ can continue to compile old source that still includes or references `auto_ptr`, even though the standard has removed it.

## Important APIs and data structures
- `std::auto_ptr_ref<_Tp1>`: the reference-semantics helper used by old `auto_ptr` conversion machinery.
- `std::auto_ptr<_Tp>`: owning smart pointer with transfer-on-copy semantics.
- Core member APIs: constructor overloads, copy/templated-copy constructors, assignment operators, `operator*`, `operator->`, `get`, `release`, `reset`, and implicit conversions to `auto_ptr_ref` and `auto_ptr<_Tp1>`.
- Specialization: `auto_ptr<void>`.
- Hosted/C++11 bridge hooks: constructors that allow `shared_ptr`, `__shared_ptr`, `__shared_count`, and `unique_ptr` to consume rvalue `auto_ptr`s.

## Control flow
The file begins by declaring `auto_ptr_ref`, then defines `auto_ptr` with a single raw pointer member `_M_ptr`. Ownership transfer is the central behavior: copy construction and copy assignment call `release()` on the source, while destruction deletes the current pointer. Dereference operators assert non-null in debug builds, `get()` exposes the raw pointer without releasing it, `release()` nulls out the owner and returns the raw pointer, and `reset()` replaces the managed object while avoiding self-reset deletion.

The legacy implicit-conversion path is implemented through the `auto_ptr_ref` constructor, `operator=(auto_ptr_ref)`, and conversion operators to `auto_ptr_ref<_Tp1>` and `auto_ptr<_Tp1>`. The file explicitly notes one broken conversion scenario tied to LWG issue 463 and leaves that behavior unfixed.

When compiling in C++11 or later, the tail of the file provides compatibility shims so `auto_ptr` can still feed modern smart pointers. Hosted builds enable internal `__shared_count` and `__shared_ptr` constructors from `std::auto_ptr&&`, while `unique_ptr` gets a converting constructor from `auto_ptr<_Up>&&`.

## Dependencies
- Includes `<bits/c++config.h>` for libstdc++ configuration/deprecation macros and `<debug/debug.h>` for `__glibcxx_assert`.
- Depends on internal smart-pointer implementation types such as `_Lock_policy`, `__shared_count`, `__shared_ptr`, `_Sp_counted_ptr`, and `shared_ptr` when the C++11 compatibility block is enabled.
- Installed as part of the `backward_headers` set from `include/Makefile.am`.

## Integration points
- Reached indirectly through public `<memory>` rather than meant for direct use.
- Bridges old source code into newer libstdc++ smart-pointer implementations by providing conversion constructors to `shared_ptr`/`unique_ptr`.
- Participates in the backward-compatibility header surface that hosted libstdc++ installs for legacy users.

## Risks
- The transfer-on-copy model is inherently unsafe by modern standards and makes value semantics surprising.
- Implicit conversion machinery can silently relinquish ownership and is one reason `auto_ptr` was deprecated and removed.
- Compatibility constructors into `shared_ptr` and `unique_ptr` preserve source compatibility but also prolong reliance on a removed abstraction.
- The file is internal and deprecated; using it directly or extending it risks depending on behavior that may disappear.

## Test/build signals
- The file is annotated as an internal header included via `@headername{memory}`, which signals tests should come through public API entrypoints.
- `_GLIBCXX11_DEPRECATED` and `_GLIBCXX11_DEPRECATED_SUGGEST("std::unique_ptr")` mark it as intentionally retained but discouraged.
- Hosted/C++11 conversion hooks are a strong signal that the testsuite likely covers interop with `shared_ptr`/`unique_ptr`, not just standalone `auto_ptr` operations.
