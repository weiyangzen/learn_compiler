# Research: sources/linux/arch/x86/entry/Makefile

## Purpose
This makefile controls how the low-level x86 entry code is built, including which objects are always present, which are feature-gated, and which compiler instrumentation must be disabled for fragile entry paths.

## Important APIs and Data Structures
- Global object list:
  - `entry.o`
  - `entry_$(BITS).o`
  - `syscall_$(BITS).o`
- Optional objects:
  - `thunk.o` under `CONFIG_PREEMPTION`
  - `entry_64_fred.o` and `entry_fred.o` under `CONFIG_X86_FRED`
  - `entry_64_compat.o` and `syscall_32.o` under `CONFIG_IA32_EMULATION`
- Build flags remove ftrace and stack protector from selected entry objects.

## Control Flow
- There is no runtime control flow; the file shapes the compile and link graph.
- It disables KASAN, UBSAN, and KCOV for this directory because entry code must remain minimal and predictable.
- It selectively removes tracing and stack-protector instrumentation from syscall and FRED entry objects to avoid altering low-level calling assumptions.

## Dependencies
- Kernel Kbuild variables such as `CC_FLAGS_FTRACE`, `CONFIG_PREEMPTION`, `CONFIG_X86_FRED`, and `CONFIG_IA32_EMULATION`.
- Architecture bitness through `$(BITS)`.

## Integration Points
- Determines whether the `entry.S`, `entry_32.S`, and related syscall files are part of the final image.
- Encodes the build-time relationship between entry stubs and optional subsystems like FRED, vDSO, and vsyscall.

## Risks
- Instrumentation settings are security- and correctness-sensitive; changing them can break stack layout or recursion behavior in entry code.
- Optional object gating must stay synchronized with the corresponding source assumptions in the entry subsystem.

## Test/Build Signals
- The key signal is successful kernel build across 32-bit, 64-bit, FRED-enabled, and IA32-emulation configs.
- Regressions often surface as early boot failures, broken syscall entry, or objtool/unwind complaints rather than ordinary unit-test failures.
