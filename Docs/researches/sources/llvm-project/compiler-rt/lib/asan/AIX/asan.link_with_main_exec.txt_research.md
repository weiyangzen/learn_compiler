# Research: sources/llvm-project/compiler-rt/lib/asan/AIX/asan.link_with_main_exec.txt

## Purpose

`asan.link_with_main_exec.txt` lists ASan C runtime symbols that AIX shared objects may need to resolve from the main executable when static sanitizer libraries are not placed into the DSO.

## Important APIs/Data Structures

The file is a linker/export configuration listing ASan report, load/store check, memory intrinsic, global registration, initialization, fake-stack, stack poisoning, shadow setter, pointer comparison, and dynamic shadow symbols.

## Control Flow

There is no executable control flow. During AIX compiler-rt configuration, CMake copies/installs this list so link steps can resolve sanitizer instrumentation references against the main executable.

## Dependencies

The list depends on the ASan runtime ABI symbol names emitted by compiler instrumentation and implemented by ASan runtime sources.

## Integration Points

`lib/asan/CMakeLists.txt` registers this file through `add_compiler_rt_cfg()` on AIX. It integrates ASan-instrumented DSOs with the executable-linked runtime.

## Risks

The list must track the runtime ABI. Missing symbols cause unresolved references, while stale symbols can mask dead ABI entries or confuse link diagnostics. It covers C/runtime instrumentation symbols but not C++ allocation operators, which are in the companion C++ file.

## Test/Build Signals

AIX ASan builds should install the config file and link ASan-instrumented executables and shared libraries without unresolved `__asan_*` or sanitizer pointer-pair symbols. Runtime smoke tests should reach `__asan_init` and detect basic load/store violations.
