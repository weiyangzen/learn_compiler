# Research: sources/llvm-project/bolt/test/X86/fatal-error.s

## Purpose
Tests fatal error reporting and nonzero exit behavior when a user-supplied function-order file cannot be opened.

## Important APIs/Data Structures
The sample binary contains `main`, `func_a`, and `func_b`; the operational input is the missing path `/DOES/NOT/EXIST` passed through `--function-order`.

Source-level symbols observed: `main`, `func_a`, `func_b`.

Relevant sections/directives observed: the test relies mainly on default text/data sections and lit commands.

## Control Flow
The lit command uses `not llvm-bolt` with user function reordering and checks for `FATAL BOLT-ERROR` with the missing path.

## Dependencies
The test is a lit-style LLVM/BOLT regression. Declared platform or expected-result constraints:
- No explicit REQUIRES/XFAIL/UNSUPPORTED directive appears in the listed file.
Toolchain dependencies are visible in the RUN lines and include the subset needed by this source, commonly `llvm-mc`, `%clang`/`%clangxx`, `ld.lld`, `llvm-bolt`, `llvm-dwarfdump`, `llvm-readelf`, `llvm-objdump`, `FileCheck`, and profile helpers when present.

## Integration Points
This integrates command-line option parsing, function-order file loading, and BOLT fatal diagnostic formatting.

## Risks
A regression could silently ignore the missing file, downgrade the error, or return success in automation.

## Test/Build Signals
Primary RUN directives:
- `RUN: llvm-mc -filetype=obj -triple x86_64-unknown-unknown %s -o %t.o`
- `RUN: %clang %cflags %t.o -o %t.exe -Wl,-q`
- `RUN: not llvm-bolt %t.exe -o %t.null \`
- `RUN:   --reorder-blocks=normal --reorder-functions=user \`
- `RUN:   --function-order=/DOES/NOT/EXIST  2>&1 \`
- `RUN:   | FileCheck --check-prefix=CHECK %s`

Representative check anchors:
- `CHECK: FATAL BOLT-ERROR: Ordered functions file "/DOES/NOT/EXIST" can't be opened`

