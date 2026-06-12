# Research: sources/llvm-project/lld/test/MachO/loh-adrp-ldr-got.s

## Purpose
This file is a Mach-O lld lit test for ARM64 GOT-indirect LOH optimization for ADRP+LDR(GOT) sequences. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The file exercises ARM64 LOH records, ADRP/ADD/LDR instruction sequences, GOT loads, relocation relaxation, and final disassembly checks. Representative symbols: `_main`, `_local`, `_external`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK-LABEL`, `L1`, `L2`, `CHECK-NEXT`, `L3`, `L4`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `aarch64`. Embedded split-file fixtures include `obj.s`, `dylib.s`.

## Integration Points
This test connects Mach-O relocation parsing, ARM64 target relaxation, LOH record interpretation, and final disassembly. It is a regression guard for code-size and addressing optimizations that depend on layout-sensitive symbol distances.

## Risks
LOH checks are layout sensitive: small instruction, alignment, or target-relaxation changes can alter disassembly while preserving functional behavior.

## Test and Build Signals
The file contains 35 lines and 6 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK-LABEL`, `L1`, `L2`, `CHECK-NEXT`, `L3`, `L4`. It only runs when lit features match `aarch64`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
