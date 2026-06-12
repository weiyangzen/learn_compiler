# Research: sources/llvm-project/libc/include/sched.yaml

## Purpose
- Describes the generated public-header contract for `sched.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.

## Important APIs/Data Structures
- Macros exported or re-exported include: `SCHED_OTHER`, `SCHED_FIFO`, `SCHED_RR`.
- Types named by this header spec include: `struct_timespec`, `time_t`, `struct_sched_param`, `size_t`, `cpu_set_t`, `pid_t`.
- Function declarations include: `__sched_getcpucount`, `__sched_getcpuisset`, `__sched_setcpuset`, `__sched_setcpuzero`, `getcpu`, `sched_get_priority_max`, `sched_get_priority_min`, `sched_getaffinity`, `sched_getcpu`, `sched_getparam`, `sched_getscheduler`, `sched_rr_get_interval`, `sched_setaffinity`, `sched_setparam`, `sched_setscheduler`, `sched_yield`.
- Header-level standards metadata: `posix`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Macro provider headers: `sched-macros.h`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `sched.h` public interface rather than a private implementation file.
- Links the libc API surface to type fragments in `llvm-libc-types` and macro fragments in `llvm-libc-macros`.
- Downstream tests and builds exercise it by generating headers and compiling code that includes the resulting public header.

## Risks
- A misspelled type, macro, guard, or function signature can generate an installed header that fails to compile or silently diverges from the C/POSIX ABI.
- Because this is declarative data, schema drift is easy to miss until the header-generation step runs.
- Conditional declarations must match feature-test and target support; incorrect guards can expose unsupported APIs.

## Test/Build Signals
- Useful signals are successful libc header generation, syntax-checking of the generated header, and compile tests that include it from C and C++ translation units.
- ABI-sensitive entries should be checked by tests that use the declared types and call prototypes, not just by YAML parsing.
- Changes in this file should be validated with the LLVM libc build target that regenerates or installs public headers.
