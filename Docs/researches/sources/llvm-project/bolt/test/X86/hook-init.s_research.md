# Research: sources/llvm-project/bolt/test/X86/hook-init.s

## Purpose
Exhaustively tests BOLT runtime instrumentation initialization hooks through ELF entry point, `DT_INIT`, and `.init_array`.

## Important APIs/Data Structures
The source defines `_start`, `_init`, `_fini`, `.init_array`, and `.fini_array`; RUN lines build PIE executables, shared objects, no-init variants, and a non-PIE dynamic executable linked with a stub library.

Source-level symbols observed: `_start`, `_init`, `_fini`.

Relevant sections/directives observed: `.init_array`, `.fini_array`.

## Control Flow
Each case first verifies the input ELF shape with `llvm-readelf`, instruments with BOLT, then verifies the chosen hook by dynamic tags, relocations, entry point, and `__bolt_runtime_start` symbol addresses.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- `REQUIRES: system-linux,bolt-runtime,target=x86_64-{{.*}}`
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates the BOLT runtime, instrumentation mode, ELF dynamic-section editing, init-array relocation rewriting, and executable/shared-library distinctions.

## Risks
Risks include hooking the wrong initialization mechanism, corrupting relocations in PIE/shared outputs, or failing binaries without `DT_INIT` unless `.init_array` or entry-point hooks are used.

## Test/Build Signals
Primary RUN directives:
- `RUN: %clang %cflags -pie %s -Wl,-q -o %t.exe`
- `RUN: llvm-readelf -d %t.exe | FileCheck --check-prefix=DYN-INIT %s`
- `RUN: llvm-readelf -l %t.exe | FileCheck --check-prefix=PH-INTERP %s`
- `RUN: llvm-readelf -r %t.exe | FileCheck --check-prefix=RELOC-PIE %s`
- `RUN: llvm-bolt %t.exe -o %t --instrument | FileCheck --check-prefix=CHECK-BOLT-RT-EP %s`
- `RUN: llvm-readelf -hdrs %t | FileCheck --check-prefix=CHECK-INIT-EP %s`
- `RUN: llvm-bolt %t.exe -o %t-no-ep --instrument --runtime-lib-init-hook=init | FileCheck --check-prefix=CHECK-BOLT-RT-INIT %s`
- `RUN: llvm-readelf -hdrs %t-no-ep | FileCheck --check-prefix=CHECK-INIT-NO-EP %s`

Representative check anchors:
- `CHECK-BOLT-RT-EP: runtime library initialization was hooked via ELF Header Entry Point`
- `CHECK-BOLT-RT-EP-NOT: runtime library initialization was hooked via DT_INIT`
- `CHECK-BOLT-RT-EP-NOT: runtime library initialization was hooked via .init_array entry`
- `CHECK-BOLT-RT-INIT-NOT: runtime library initialization was hooked via ELF Header Entry Point`
- `CHECK-BOLT-RT-INIT: runtime library initialization was hooked via DT_INIT`
- `CHECK-BOLT-RT-INIT-NOT: runtime library initialization was hooked via .init_array entry`
- `CHECK-BOLT-RT-INIT-ARRAY-NOT: runtime library initialization was hooked via ELF Header Entry Point`
- `CHECK-BOLT-RT-INIT-ARRAY-NOT: runtime library initialization was hooked via DT_INIT`

