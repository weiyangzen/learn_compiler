# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/compress_stack_depot.cpp

## Purpose
checks sanitizer common runtime behavior for `compress_stack_depot`; lit directives include RUN, UNSUPPORTED, XFAIL. Source comments indicate: Ubsan does not store stacks. FIXME: Fails for unknown reason. Similar to D114934, something is broken with background thread on THUMB and Asan..

## Important APIs/Data Structures
Targeted APIs/symbols: `new`, `__sanitizer_sandbox_arguments`, `__sanitizer_sandbox_on_notify`. Local functions/classes: `main(int argc, char *argv[])`. Data structures/globals detected: `x`.

## Control Flow
Defined entry/helper units include `main(int argc, char *argv[])`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<sanitizer/common_interface_defs.h>`, `<memory>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 54 lines, 1801 bytes. Directive mix: 6 `RUN`, 2 `UNSUPPORTED`, 1 `XFAIL`. Representative lines: `RUN: %clangxx %s -fsanitize-memory-track-origins=1 -o %t`; `RUN: %env_tool_opts="compress_stack_depot=0:malloc_context_size=128:verbosity=1" %run %t 2>&1 | FileCheck %s --implicit-check-not="StackDepot rel`; `RUN: %env_tool_opts="compress_stack_depot=-1:malloc_context_size=128:verbosity=1" %run %t 2>&1 | FileCheck %s --check-prefixes=COMPRESS`; `RUN: %env_tool_opts="compress_stack_depot=-2:malloc_context_size=128:verbosity=1" %run %t 2>&1 | FileCheck %s --check-prefixes=COMPRESS`; `RUN: %env_tool_opts="compress_stack_depot=1:malloc_context_size=128:verbosity=1" %run %t 2>&1 | FileCheck %s --check-prefixes=COMPRESS,THREAD`; `RUN: %env_tool_opts="compress_stack_depot=2:malloc_context_size=128:verbosity=1" %run %t 2>&1 | FileCheck %s --check-prefixes=COMPRESS,THREAD`; `UNSUPPORTED: ubsan`; `UNSUPPORTED: target=s390x{{.*}}`.
