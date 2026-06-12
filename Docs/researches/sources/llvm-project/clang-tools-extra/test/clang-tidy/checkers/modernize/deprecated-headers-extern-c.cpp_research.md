# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/deprecated-headers-extern-c.cpp

## Purpose
This Linux-specific test verifies `modernize-deprecated-headers` behavior around `extern "C"` linkage blocks, system headers, and the `CheckHeaderFile` option.

## Important APIs/Data Structures
- Setup RUN commands copy `mysystemlib.h` and `mylib.h` into temporary system/user directories to stabilize diagnostic path ordering.
- Two `%check_clang_tidy -std=c++11` invocations differ by `modernize-deprecated-headers.CheckHeaderFile: 'true'`.
- `EXTERN_C` macro tests macro-spelled C linkage blocks.
- `REQUIRES: system-linux` constrains execution.

## Control Flow
The test creates temporary include directories, then runs clang-tidy with `--header-filter='.*' --system-headers`. It expects normal warnings outside C linkage and inside `extern "C++"`, suppresses warnings in nested `extern "C"` forms, suppresses system-header diagnostics by default, and enables a user-header diagnostic only when `CheckHeaderFile` is true.

## Dependencies
It depends on `Inputs/deprecated-headers/mysystemlib.h`, `mylib.h`, and local deprecated header fixtures. Shell commands `mkdir` and `cp` are part of the lit setup.

## Integration Points
The file integrates the check with preprocessor include handling, source manager system-header classification, language linkage state, macro-defined linkage, header filters, and check options.

## Risks
A regression could warn inside C linkage regions where C headers are intentional, fail to respect system-header suppression, or miss user-header diagnostics under `CheckHeaderFile`. Path ordering sensitivity is explicitly mitigated by copying inputs into `%t`.

## Test/Build Signals
Passing requires the two RUN configurations to produce the `DEFAULT` warnings and, only with the option enabled, the `CHECK-HEADER-FILE` warning from `mylib.h`. The test is only expected on Linux systems.
