# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/print-stack-trace-in-code-loaded-after-fork.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `print stack trace in code loaded after fork`. Its own leading comment states: rdar://problem/61793759 and rdar://problem/62126022.

## Important APIs/Data Structures
The file includes `<stdio.h>`, `<sanitizer/common_interface_defs.h>`, `<assert.h>`, `<dlfcn.h>`, `<stdlib.h>`, `<sys/wait.h>`, `<unistd.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx %s -g -DSHARED_LIB -shared -o %t_shared_lib.dylib`

## Dependencies
header dependencies: `<stdio.h>`, `<sanitizer/common_interface_defs.h>`, `<assert.h>`, `<dlfcn.h>`, `<stdlib.h>`, `<sys/wait.h>`, `<unistd.h>`; unsupported on `lsan`; expected failures for `iossim`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `%clangxx %s -g -DSHARED_LIB -shared -o %t_shared_lib.dylib`, `%clangxx %s -g -USHARED_LIB -o %t_loader`, `%env_tool_opts=verbosity=3 %run %t_loader %t_shared_lib.dylib > %t_loader_output.txt 2>&1`. FileCheck/output assertions include `CHECK-STACKTRACE: #0{{( *0x.* *in *)?}}  __sanitizer_print_stack_trace`, `CHECK-STACKTRACE: #1{{( *0x.* *in *)?}} PrintStack {{.*}}print-stack-trace-in-code-loaded-after-fork.cpp:[[@LINE+1]]`, `CHECK: child: [[CHILD_PID:[0-9]+]]`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 5; first is `%clangxx %s -g -DSHARED_LIB -shared -o %t_shared_lib.dylib` CHECK directives: 5; sample `CHECK-STACKTRACE: #0{{( *0x.* *in *)?}}  __sanitizer_print_stack_trace` UNSUPPORTED: lsan XFAIL: iossim
