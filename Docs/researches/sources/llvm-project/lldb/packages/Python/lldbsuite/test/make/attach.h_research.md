# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/make/attach.h

## Purpose

`attach.h` provides a portable `lldb_enable_attach()` hook for LLDB test inferiors that need to allow debugger attachment on platforms with ptrace restrictions.

## Important APIs and Data Structures

- `lldb_enable_attach()` is a macro rather than a function.
- On Linux it calls `prctl(PR_SET_PTRACER, PR_SET_PTRACER_ANY, 0, 0, 0)`.
- It defines `PR_SET_PTRACER` and `PR_SET_PTRACER_ANY` when older Android headers do not provide them.
- On non-Linux platforms the macro expands to an empty statement.

## Control Flow

Tests include the header and invoke `lldb_enable_attach()` from the inferior process before LLDB attempts to attach. Linux builds perform a best-effort `prctl` call and discard the result; all other builds do nothing.

## Dependencies

Linux builds depend on `<sys/prctl.h>`. Non-Linux builds have no additional dependencies from this header.

## Integration Points

This header integrates test programs with Linux Yama/ptrace restrictions and Android's historically incomplete `prctl` constants. It is typically consumed by small test C/C++ programs built through `Makefile.rules`.

## Risks

The Linux operation is intentionally best-effort, so tests may still fail to attach if kernel policy, sandboxing, or permissions reject the call. Because failures are ignored, diagnosis moves to the later debugger attach failure rather than this setup point.

## Test/Build Signals

Build success shows the relevant `prctl` constants are available or provided by the fallback definitions. Runtime success is observed when LLDB can attach to a test inferior that would otherwise be blocked by ptrace policy.
