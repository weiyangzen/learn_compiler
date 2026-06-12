# Research: sources/linux/tools/perf/trace/beauty/arch_errno_names.sh

## Purpose
This shell script generates C code mapping errno numbers to errno names for each architecture that has a tools UAPI errno header, plus a generic fallback.

## Important APIs/data structures
Important shell functions are `arch_string()`, `asm_errno_file()`, `create_errno_lookup_func()`, `process_arch()`, and `create_arch_errno_table_func()`. The generated C exposes per-architecture `errno_to_name__<arch>()` functions and an `arch_syscalls__strerrno_function(const char *arch)` dispatcher.

## Control flow
The script reads the compiler path and tools directory from arguments, emits a C header with `#include <string.h>`, discovers architectures with `arch/*/include/uapi/asm/errno.h`, preprocesses each errno header with `$gcc -E -dM`, filters `#define E... <number>` macros, sorts by numeric errno, and prints switch cases. It then emits a dispatcher that matches normalized architecture names and falls back to generic.

## Dependencies
It depends on a working C preprocessor, `grep`, `awk`, `sort`, `sed`, shell iteration, and the tools UAPI header tree. It assumes errno macros are simple numeric definitions after preprocessing.

## Integration points
The output is included by `arch_errno_names.c` and used by perf trace syscall error formatting, especially when processing traces from architectures other than the host.

## Risks
Regex filtering can miss non-decimal or expression-based errno definitions. Duplicate errno values are reduced by numeric sorting but architecture quirks can still affect names. The fallback to generic may hide missing architecture-specific headers.

## Test/build signals
Generation success produces valid C with lookup functions and a dispatcher. Build success of `arch_errno_names.c` confirms the generated output is syntactically valid; runtime signal is correct errno name display for multiple architecture strings.
