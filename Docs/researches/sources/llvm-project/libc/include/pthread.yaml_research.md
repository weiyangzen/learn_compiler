# Research: sources/llvm-project/libc/include/pthread.yaml

## Purpose
- Describes the generated public-header contract for `pthread.h` in LLVM libc's header specification layer.
- Acts as declarative input for header generation: it lists visible macros, exported types, functions, objects, standards metadata, and optional guards instead of implementing runtime behavior.

## Important APIs/Data Structures
- Macros exported or re-exported include: `PTHREAD_NULL`, `PTHREAD_CREATE_JOINABLE`, `PTHREAD_CREATE_DETACHED`, `PTHREAD_MUTEX_NORMAL`, `PTHREAD_MUTEX_ERRORCHECK`, `PTHREAD_MUTEX_RECURSIVE`, `PTHREAD_MUTEX_DEFAULT`, `PTHREAD_MUTEX_STALLED`, `PTHREAD_MUTEX_ROBUST`, `PTHREAD_BARRIER_SERIAL_THREAD`, `PTHREAD_ONCE_INIT`, `PTHREAD_PROCESS_PRIVATE`, `PTHREAD_PROCESS_SHARED`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_COND_INITIALIZER`, `PTHREAD_RWLOCK_INITIALIZER`, `PTHREAD_STACK_MIN`, `PTHREAD_RWLOCK_PREFER_READER_NP`, `PTHREAD_RWLOCK_PREFER_WRITER_NP`, `PTHREAD_RWLOCK_PREFER_WRITER_NONRECURSIVE_NP`.
- Types named by this header spec include: `pthread_t`, `pthread_once_t`, `pthread_mutex_t`, `pthread_mutexattr_t`, `pthread_barrier_t`, `pthread_barrierattr_t`, `pthread_key_t`, `pthread_cond_t`, `pthread_condattr_t`, `pthread_rwlock_t`, `pthread_rwlockattr_t`, `pthread_attr_t`, `pthread_spinlock_t`, `pthread_id_np_t`.
- Function declarations include: `pthread_atfork`, `pthread_attr_destroy`, `pthread_attr_getdetachstate`, `pthread_attr_getguardsize`, `pthread_attr_getschedparam`, `pthread_attr_getstack`, `pthread_attr_getstacksize`, `pthread_attr_init`, `pthread_attr_setdetachstate`, `pthread_attr_setguardsize`, `pthread_attr_setschedparam`, `pthread_attr_setstack`, `pthread_attr_setstacksize`, `pthread_condattr_destroy`, `pthread_condattr_getclock`, `pthread_condattr_getpshared`, `pthread_condattr_init`, `pthread_condattr_setclock`, `pthread_condattr_setpshared`, `pthread_cond_broadcast`, `pthread_cond_clockwait`, `pthread_cond_destroy`, `pthread_cond_init`, `pthread_cond_signal`, `pthread_cond_timedwait`, `pthread_cond_wait`, `pthread_create`, `pthread_detach`, `pthread_equal`, `pthread_exit`.
- Header-level standards metadata: `posix`.

## Control Flow
- There is no executable control flow; consumers load this YAML as data during LLVM libc header generation.
- Generation proceeds from the top-level header name through macro/type/function lists, applying per-declaration standards and guard metadata when emitting C declarations.

## Dependencies
- Macro provider headers: `pthread-macros.h`.
- Named type entries resolve to matching files under the LLVM libc type include directory during generation.
- The file depends on the generator's YAML schema for keys such as `header`, `macros`, `types`, `functions`, `standards`, and `guard`.

## Integration Points
- Feeds the generated `pthread.h` public interface rather than a private implementation file.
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
