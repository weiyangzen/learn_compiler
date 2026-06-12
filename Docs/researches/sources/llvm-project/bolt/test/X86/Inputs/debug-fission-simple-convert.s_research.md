# Research: sources/llvm-project/bolt/test/X86/Inputs/debug-fission-simple-convert.s

## Purpose
- %bb.0:                                # %entry
- In this subset it represents `X86 BOLT test input coverage` and should be read as a focused test/fixture rather than production BOLT implementation code.

## Important APIs/Data Structures
- Assembly labels/symbols: _Z7doStuffi, .Lfunc_begin0, .Ltmp0, .Ltmp1, .Ltmp2, .LBB0_2, .Ltmp3, .LBB0_3, .Ltmp4, .Lfunc_end0, _Z8doStuff2i, .Lfunc_begin1, .Ltmp5, .Ltmp6, .Lfunc_end1, _Z6_startv, .Lfunc_begin2, .Ltmp7.
- Assembler directives include .text, .file, .section, .globl, .p2align, .type, .Lfunc_begin0:, .loc, .cfi_startproc, .cfi_def_cfa_offset, .cfi_offset, .cfi_def_cfa_register, .Ltmp0:, .Ltmp1:, .Ltmp2:, .LBB0_2:, .Ltmp3:, .LBB0_3:.
- Section references include .text._Z7doStuffi, .text._Z8doStuff2i, .text._Z6_startv, .debug_abbrev, .debug_info, .debug_ranges, .debug_str, .debug_str.dwo, .debug_str_offsets.dwo, .debug_info.dwo, .debug_abbrev.dwo, .debug_addr.

## Control Flow
- The file is a passive input fixture; control flow is supplied by tests that compile, assemble, or read it.

## Dependencies
- No direct external dependency is declared in this file; consumers inherit the BOLT lit environment.

## Integration Points
- Belongs to X86 BOLT test input coverage.
- Acts as a reusable input fixture for tests outside this file rather than a standalone lit test.

## Risks
- The main risk is fixture drift: symbol names, labels, section names, or expected tool output can stop matching the consuming tests.

## Test/Build Signals
- Source size: 446 lines, 19542 bytes.
- No local CHECK directives were found.
