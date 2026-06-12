# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Posix/fts.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `fts`. Its own leading comment states: Skip recursively subdirectories

## Important APIs/Data Structures
The file includes `<sys/param.h>`, `<sys/types.h>`, `<sys/stat.h>`, `<assert.h>`, `<fts.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s`

## Dependencies
header dependencies: `<sys/param.h>`, `<sys/types.h>`, `<sys/stat.h>`, `<assert.h>`, `<fts.h>`, `<stdio.h>`, `<stdlib.h>`; unsupported on `darwin, target={{.*(linux|solaris).*}}`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Posix; representative commands: `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: Number of files in /etc: '{{.*}}'`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Posix-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 1; first is `%clangxx -O0 -g %s -o %t && %run %t 2>&1 | FileCheck %s` CHECK directives: 1; sample `CHECK: Number of files in /etc: '{{.*}}'` UNSUPPORTED: darwin, target={{.*(linux|solaris).*}}
