# Research: sources/linux/tools/arch/x86/tools/gen-cpu-feature-names-x86.awk

## Purpose
This AWK script generates a C array that maps x86 CPU feature and bug bit positions to their preprocessor symbol names. It is intended to consume `cpufeatures.h` and emit `cpu-feature-names.c` style initializer data.

## Important APIs/Data Structures
The generated artifact is `static const char *cpu_feature_names[(NCAPINTS+NBUGINTS)*32]`. Feature defines are emitted as direct indexes, while bug defines are offset by `NCAPINTS*32`. The main parsing regex, `value_expr = "\\([0-9*+ ]+\\)"`, extracts parenthesized arithmetic expressions from `#define X86_FEATURE_*` and `#define X86_BUG_*` lines.

## Control Flow
`BEGIN` prints the file banner and array opener. Lines matching `^#define X86_FEATURE_` are scanned for a parenthesized bit expression and generate entries like `[value] = "X86_FEATURE_NAME"`. Lines matching `^#define X86_BUG_` generate entries in the bug range. `END` closes the array.

## Dependencies
The script depends on AWK, the lexical shape of x86 `cpufeatures.h`, and C compile-time definitions for `NCAPINTS` and `NBUGINTS`. It assumes the desired index is written as a parenthesized expression containing only digits, `*`, `+`, and spaces.

## Integration Points
It integrates with x86 tooling or kernel build rules that need printable feature names from `cpufeatures.h`. The output is C source included or compiled by code that wants to turn CPU capability bit positions into strings.

## Risks
The parser is intentionally narrow. If `cpufeatures.h` changes to use macros, shifts, tabs inside expressions, or non-parenthesized numeric forms, entries may be skipped. There is no duplicate detection or validation of array bounds. The emitted string is `$2`, so it preserves the macro name rather than a shortened display name.

## Test/Build Signals
A healthy signal is successful AWK execution against the target `cpufeatures.h` followed by C compilation of the generated file. Spot checks should verify at least one normal feature index and one `X86_BUG_*` index land in the expected array positions.
