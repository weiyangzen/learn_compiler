# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/cfi.cpp

## Purpose
Smoke test for CFI + HWASAN.

## Important APIs and Data Structures
functions `main`, `f`.

## Control Flow
Lit compiles the source with the sanitizer substitution for HWAddressSanitizer. At runtime the test runs a compact main program or top-level fixture focused on the filename scenario. The observed stderr/stdout is matched with FileCheck: FileCheck prefixes CHECK.

## Dependencies
Depends on lit substitutions from the relevant sanitizer configuration; FileCheck output matching.

## Integration Points
Integrates with the compiler-rt HWAddressSanitizer regression suite as a focused executable test. It exercises runtime behavior through the public sanitizer ABI, intercepted libc/libc++ APIs, compiler instrumentation, and lit substitutions such as `%run` and sanitizer-specific compiler wrappers.

## Risks
platform gating is explicit: REQUIRES: android diagnostic text and address-format regexes must remain stable enough for FileCheck

## Test and Build Signals
RUN commands include %clangxx_hwasan -fsanitize=cfi -fno-sanitize-trap=cfi -flto -fvisibility=hidden %s -o %t; not %run %t 2>&1 | FileCheck %s; FileCheck prefixes CHECK; negative executions are expected to fail under the sanitizer.
