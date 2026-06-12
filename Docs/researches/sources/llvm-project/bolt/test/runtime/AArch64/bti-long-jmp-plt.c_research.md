# Research: sources/llvm-project/bolt/test/runtime/AArch64/bti-long-jmp-plt.c

## Purpose
This test checks that BOLT patches PLT entries with BTI instructions when long-jump stubs target PLTs in a BTI-enabled AArch64 executable.

## Important APIs and Data Structures
It uses a split-file source containing `link.ld` and a C program. The important symbols/sections are `.plt`, `abort@plt` or libc PLT entries, and a large `space` object that forces far code placement.

## Control Flow
The test creates a custom layout with `.plt` before `.text`, builds with `-z force-bti`, runs BOLT, dumps `.plt` before and after rewriting, and checks that the BOLTed PLT begins with `bti c`.

## Dependencies
It depends on split-file, clang targeting AArch64 Linux, lld linker scripts, BOLT long-jump stub generation, objdump, and FileCheck.

## Integration Points
It integrates BTI enforcement with BOLT's long-branch/PLT patching logic.

## Risks
The large data fill and linker layout are important; if distances no longer force stubs, the tested path may not execute. PLT formatting can vary by linker.

## Test/Build Signals
Signals are BOLT detecting BTI, pre-BOLT PLT without `bti`, and post-BOLT PLT with `bti c` before the normal PLT sequence.
