# Research: sources/llvm-project/bolt/test/X86/internal-call-instrument-so.s

## Purpose
Checks instrumentation of a shared object containing internal calls and computed jumps.

## Important APIs/Data Structures
The shared-library fixture defines `_start`, several local jump labels, `_fini`, `_init`, and data symbol `var`; it links with explicit `-fini` and `-init`.

Source-level symbols observed: `_start`, `_fini`, `_init`, `var`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
BOLT instruments the shared object with relocations enabled; the absence of FileCheck means successful completion is the build signal.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux,bolt-runtime,target=x86_64{{.*}}`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
It integrates instrumentation with shared-library ELF semantics, internal control-flow recovery, relocations, and init/fini hooks.

## Risks
Internal calls or computed jumps can confuse CFG recovery during instrumentation and lead to invalid probes or relocation failures.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: llvm-strip --strip-unneeded %t.o`
- `RUN: ld.lld %t.o -o %t.exe -q -shared -fini=_fini -init=_init`
- `RUN: llvm-bolt --instrument %t.exe --relocs -o %t.out`

Representative check anchors:
- The test is primarily success/failure driven rather than FileCheck-anchor driven.

