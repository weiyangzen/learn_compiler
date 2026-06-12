# Research: sources/llvm-project/compiler-rt/test/safestack/buffer-copy-vla.c

## Purpose
This file is a SafeStack test/configuration unit for `buffer copy vla`. Its own leading comment states: Test that loads/stores work correctly for VLAs on the unsafe stack.

## Important APIs/Data Structures
The file includes `"utils.h"`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clang_safestack %s -o %t`

## Dependencies
header dependencies: `"utils.h"`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack %s -o %t`, `%run %t`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
the main risk is silent drift between harness configuration and the runtime/library behavior being asserted

## Test/Build Signals
RUN directives: 2; first is `%clang_safestack %s -o %t`
