# Research: sources/llvm-project/libunwind/test/remember_state_leak.pass.sh.s

## Purpose

This assembly test checks that `DW_CFA_remember_state` allocations are cleaned up when unwinding stops before a matching `DW_CFA_restore_state` is parsed.

## Important APIs and Data Structures

It uses `_Unwind_Exception`, `_Unwind_ForcedUnwind`, a callback that returns `_URC_NO_REASON`, and CFI directives `.cfi_remember_state` and `.cfi_restore_state`.

## Control Flow

The hand-written x86_64 `main` adjusts stack alignment, allocates an unwind exception object, emits remembered CFI state, calls `_Unwind_ForcedUnwind`, then has a restore-state directive after the call. During unwinding the parser stops at the current PC, so cleanup must release the remembered state that was not restored.

## Dependencies

The test requires x86_64, excludes Windows and Apple, excludes MSAN, and builds non-PIE. It relies on ASan-enabled libunwind builds to expose the leak.

## Integration Points

It targets DWARF parser state-stack handling and the allocation/free macros from `config.h` used for remembered states.

## Risks

The leak is visible only under suitable sanitizing or allocator diagnostics. Assembly and CFI must remain synchronized with the intended source translation.

## Test and Build Signals

Passing means the program runs without sanitizer leak failure. ASan leak reports or forced-unwind crashes indicate remembered-state cleanup regressions.
