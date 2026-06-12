# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/symbolize_stack_fp.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `symbolize stack fp`. Its own leading comment states: When the main program doesn't use .eh_frame, the slow unwinder does not work. Test that we can fall back to the fast unwinder. On android %t is a wrapper python script so llvm-readelf will fail. Fast unwinder does not work with Thumb code

## Important APIs/Data Structures
The file includes `<sanitizer/common_interface_defs.h>`, `<vector>`; defines functions `__attribute__`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `__attribute__` shaping setup or callbacks. The primary lit command is `%clangxx -O0 -g1 -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer %s -o %t`

## Dependencies
header dependencies: `<sanitizer/common_interface_defs.h>`, `<vector>`; unsupported on `android`, `target={{.*thumb.*}}`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx -O0 -g1 -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer %s -o %t`, `llvm-readelf -S %t | FileCheck %s --check-prefix=SEC`, `%run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: {{vector<.*vector<.*vector<.*vector<.*vector<}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx -O0 -g1 -fno-exceptions -fno-unwind-tables -fno-asynchronous-unwind-tables -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer %s -o %t` CHECK directives: 1; sample `CHECK: {{vector<.*vector<.*vector<.*vector<.*vector<}}` UNSUPPORTED: android, target={{.*thumb.*}}
