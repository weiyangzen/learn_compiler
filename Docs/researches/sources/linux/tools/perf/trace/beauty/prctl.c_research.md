# Research: sources/linux/tools/perf/trace/beauty/prctl.c

## Purpose
Formats `prctl(2)` option arguments and selected option-specific operands.

## Important APIs/Data Structures
Uses generated `prctl_option_array.c`, `DEFINE_STRARRAY(prctl_options, PR_)`, `prctl__scnprintf_set_mm`, and syscall formatters for option, arg2, and arg3.

## Control Flow
The option formatter decodes the first argument and sets `arg->mask` for option-specific ignored arguments. Arg2 decodes `PR_SET_MM_*` suboptions for `PR_SET_MM`, prints `PR_SET_NAME` pointers as hex, and otherwise uses numeric formatting. Arg3 is hex for `PR_SET_MM`.

## Dependencies
Depends on `<linux/prctl.h>`, generated option arrays, and perf syscall masking.

## Integration Points
Integrated into perf trace prctl syscall argument descriptions, where option selection changes the meaning of later arguments.

## Risks
Only a subset of prctl options has explicit argument masking. New options may display unused args or miss specialized decoding until updated.

## Test/Build Signals
Build signal is generated array compilation. Runtime signals are `PR_*` option names and cleaner hidden unused arguments.
