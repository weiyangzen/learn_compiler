# Research: sources/llvm-project/bolt/test/X86/dwarf5-debug-line-print.s

## Purpose

This test verifies that BOLT's debug-info printing path can attach DWARF5 line information as comments to lowered instructions.

## Important APIs/Data Structures

- `.debug_info` is DWARF5 and uses indexed string forms, `DW_FORM_addrx`, `DW_AT_addr_base`, and `.debug_addr`.
- `.debug_line` is generated from a DWARF5 `.file 0 ... md5 ...` and `.loc` directives.
- `llvm-bolt --print-debug-info --print-after-lowering` emits instruction comments with resolved source locations.
- FileCheck looks for the printed instruction comment on `xorq %rdi, %rdi`.

## Control Flow

The source models a naked `_start` function implemented with inline assembly for an exit syscall. Its first instruction is associated with `main.c:2:5` through `.loc`. The RUN pipeline assembles and links the DWARF5 object, runs BOLT with debug-info printing after lowering, and checks that the printed lowered instruction includes the resolved source file, line, and column comment.

## Dependencies

The test depends on Linux, x86_64 assembly, DWARF5 line tables, `.debug_str_offsets`, `.debug_addr`, `llvm-mc`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration Points

This file integrates with BOLT's internal instruction annotation and debug-line lookup after lowering. It confirms that DWARF5 indexed strings and address tables resolve far enough for human-readable debug comments.

## Risks

Printing output is formatting-sensitive. Changes to BOLT's instruction printer, line-comment syntax, or register formatting can break the check without changing binary behavior. A real regression would leave DWARF5 line records unresolved or attach comments to the wrong lowered instruction.

## Test/Build Signals

The required signal is BOLT output containing `xorq    %rdi, %rdi # debug line main.c:2:5` while running with `--update-debug-sections --print-debug-info --print-after-lowering`.
