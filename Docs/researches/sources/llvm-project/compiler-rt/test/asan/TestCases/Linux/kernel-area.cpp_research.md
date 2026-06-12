# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/kernel-area.cpp

## Purpose
Test that kernel area is not sanitized on 32-bit machines.

## Important APIs/Data Structures
Primary local definitions: `main`.

## Control Flow
Execution enters `main`.

## Dependencies
lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. requires `i386-target-arch, shadow-scale-3`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with Linux-specific ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `kernel-32-bits: || `[0x38{{0+}}, 0xb{{f+}}]` || HighMem    ||`, `kernel-32-bits: || `[0x27{{0+}}, 0x37{{f+}}]` || HighShadow ||`, `kernel-32-bits: || `[0x24{{0+}}, 0x26{{f+}}]` || ShadowGap  ||`, `kernel-64-bits: || `[0x4{{0+}}, 0x{{f+}}]` || HighMem    ||`. REQUIRES gates: `i386-target-arch, shadow-scale-3`. XFAIL markers: `android`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan %s -o %t`
- Representative checks: `kernel-32-bits: || `[0x38{{0+}}, 0xb{{f+}}]` || HighMem    ||`, `kernel-32-bits: || `[0x27{{0+}}, 0x37{{f+}}]` || HighShadow ||`, `kernel-32-bits: || `[0x24{{0+}}, 0x26{{f+}}]` || ShadowGap  ||`, `kernel-64-bits: || `[0x4{{0+}}, 0x{{f+}}]` || HighMem    ||`, `kernel-64-bits: || `[0x28{{0+}}, 0x3{{f+}}]` || HighShadow ||`
