# Research: sources/llvm-project/bolt/test/X86/instrumentation-eh_frame_hdr.cpp

## Purpose
Checks that instrumentation keeps `.eh_frame_hdr` inside the bounds of the last LOAD segment for a static binary.

## Important APIs/Data Structures
The C++ file defines a minimal `_start` that returns zero; the test compiles statically and instruments with a runtime data file and sleep time.

Source-level symbols observed: no exported symbols in this source fixture.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
`llvm-readelf -SW` and program-header output are combined so FileCheck can compare `.eh_frame_hdr` address against the last LOAD virtual address and memory size.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux,bolt-runtime,target=x86_64{{.*}}`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates BOLT instrumentation layout, static ELF segment sizing, exception-frame header placement, and readelf-based validation.

## Risks
If `.eh_frame_hdr` is placed outside a loadable segment, runtime unwinding metadata can be inaccessible or invalid.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clangxx %cxxflags -static -Wl,-q %s -o %t.exe -Wl,--entry=_start`
- `RUN: llvm-bolt %t.exe -o %t.instr -instrument \`
- `RUN:   --instrumentation-file=%t.fdata -instrumentation-sleep-time=1`
- `RUN: llvm-readelf -SW %t.instr | grep -v bolt > %t.sections`
- `RUN: llvm-readelf -lW %t.instr | grep LOAD | tail -n 1 >> %t.sections`
- `RUN: FileCheck %s < %t.sections`

Representative check anchors:
- `CHECK: {{.*}} .eh_frame_hdr PROGBITS [[#%x, EH_ADDR:]]`
- `CHECK: LOAD 0x[[#%x, LD_OFFSET:]] 0x[[#%x, LD_VADDR:]] 0x[[#%x, LD_FSIZE:]]`
- `CHECK-SAME: 0x[[#%x, LD_MEMSIZE:]]`
- `CHECK-SAME: [[#LD_VADDR + LD_MEMSIZE - max(LD_VADDR + LD_MEMSIZE,EH_ADDR)]]`

