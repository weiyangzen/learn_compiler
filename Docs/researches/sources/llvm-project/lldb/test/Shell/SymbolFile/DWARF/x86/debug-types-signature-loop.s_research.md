# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-types-signature-loop.s

## Purpose
This test constructs a recursive or looping type-signature scenario and verifies that LLDB reports an invalid type instead of recursing indefinitely or crashing. The queried global is `e`.

## Important APIs/Data Structures
The file contains a global object `e`, `.debug_info` units, `.debug_abbrev`, `.debug_str`, and type references involving `DW_AT_signature`/type-unit-style references. The data is arranged so the type size cannot be determined safely.

## Control Flow
`llvm-mc` assembles an object, `ld.lld` links it, and LLDB runs `target variable e`. During type completion, LLDB encounters the loop and must emit a controlled diagnostic rather than producing a bogus value.

## Dependencies
Requires `lld`. Depends on `llvm-mc`, `ld.lld`, LLDB, FileCheck, and type-completion diagnostics.

## Integration Points
This integrates SymbolFileDWARF type signature resolution with LLDB's compiler type construction and error propagation for invalid recursive definitions.

## Risks
The risk is unbounded recursion, stack overflow, or silently accepting an incomplete type with a made-up size. Offset-sensitive handwritten DWARF can also make the failure mode disappear if changed carelessly.

## Test and Build Signals
The expected signal is `error: invalid type: cannot determine size` from `target variable e`.
