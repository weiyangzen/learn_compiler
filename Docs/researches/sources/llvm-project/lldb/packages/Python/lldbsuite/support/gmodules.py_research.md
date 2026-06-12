# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/support/gmodules.py

## Purpose
`gmodules.py` detects whether a compiler is Clang and advertises `-gmodules` support.

## Important APIs/Data Structures
`GMODULES_SUPPORT_MAP` caches compiler-path results. `GMODULES_HELP_REGEX` matches `-gmodules` in compiler help output. `is_compiler_clang_with_gmodules(compiler_path)` returns a cached boolean for a compiler path.

## Control Flow
The public function first checks the cache. On a miss, it rejects compiler basenames that do not contain `clang`; otherwise it runs `<compiler> --help` through `os.popen`, searches for the option, stores the result, and returns it.

## Dependencies
It imports `os` and `re`. It depends on shell execution of the compiler path.

## Integration Points
The LLDB test harness can use this helper to decide whether to enable or skip tests using Clang debug modules.

## Risks
The command is built as a string, so compiler paths with shell metacharacters are risky. The basename check is heuristic and may reject wrappers or accept unusual names. Help output can change, causing false negatives.

## Test/Build Signals
Expected signals are stable true/false results per compiler and reduced repeated probing via `GMODULES_SUPPORT_MAP`. Misclassification shows up as gmodules tests being skipped incorrectly or attempted with an unsupported compiler.
