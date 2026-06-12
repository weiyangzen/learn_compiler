# Research: sources/llvm-project/libc/include/signal.yaml

## Purpose
- Describes the generated public-header contract for `signal.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.

## Important APIs/Data Structures
- Macros exported or re-exported include: `SIGABRT`, `SIGFPE`, `SIGILL`, `SIGINT`, `SIGSEGV`, `SIGTERM`, `SIG_ERR`, `SIG_DFL`, `SIG_IGN`.
- Types named by this header spec include: `pid_t`, `sig_atomic_t`, `sighandler_t`, `siginfo_t`, `sigset_t`, `stack_t`, `struct_sigaction`, `union_sigval`.
- Function declarations include: `kill`, `raise`, `sigaction`, `sigaddset`, `sigaltstack`, `sigdelset`, `sigemptyset`, `sigfillset`, `signal`, `sigprocmask`, `pthread_sigmask`.
- Header-level standards metadata: `stdc`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Macro provider headers: `signal-macros.h`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `signal.h` public interface rather than a private implementation file.
- Links the libc API surface to type fragments in `llvm-libc-types` and macro fragments in `llvm-libc-macros`.
- Downstream tests and builds exercise it by generating headers and compiling code that includes the resulting public header.

## Risks
- A misspelled type, macro, guard, or function signature can generate an installed header that fails to compile or silently diverges from the C/POSIX ABI.
- Because this is declarative data, schema drift is easy to miss until the header-generation step runs.
- Conditional declarations must match feature-test and target support; incorrect guards can expose unsupported APIs.
- Function-pointer signatures require special care because malformed YAML fragments can still look superficially valid.

## Test/Build Signals
- Useful signals are successful libc header generation, syntax-checking of the generated header, and compile tests that include it from C and C++ translation units.
- ABI-sensitive entries should be checked by tests that use the declared types and call prototypes, not just by YAML parsing.
- Changes in this file should be validated with the LLVM libc build target that regenerates or installs public headers.
