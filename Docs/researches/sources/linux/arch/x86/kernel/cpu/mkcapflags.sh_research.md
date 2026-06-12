# Research: sources/linux/arch/x86/kernel/cpu/mkcapflags.sh

## Purpose
This shell script generates C arrays of x86 capability, bug, and optionally VMX feature names from feature-definition headers. It is a build-time code-generation utility, not a runtime kernel component.

## Important APIs/Data Structures
- `dump_array()`: the core shell function. It parses `#define` lines from an input header, extracts quoted comment strings, lowercases them, and emits designated initializers into a C array.
- Output arrays:
  - `x86_cap_flags`
  - `x86_bug_flags`
  - `x86_vmx_flags` when `CONFIG_X86_VMX_FEATURE_NAMES` is enabled
- Inputs:
  - `$1`: output path
  - `$2`: CPU feature header
  - `$3`: VMX feature header

## Control Flow
The script enables `set -e`, installs a trap to delete the output on failure, then writes a generated C translation fragment to `$OUT`. It emits header guards/includes, calls `dump_array()` for capability and bug arrays, and conditionally emits VMX data under a preprocessor guard. Within `dump_array()`, `sed`, `read`, `tr`, and `printf` are used to transform header definitions into aligned C initializers.

## Dependencies
- Relies on POSIX shell plus external tools `sed`, `wc`, `printf`, and `tr`.
- Assumes the input headers encode user-facing strings in `/* "..." */` comments next to `#define` feature lines.

## Integration Points
- Integrates with the kernel build system as a generator for name arrays consumed elsewhere in x86 CPU-feature reporting.
- The produced code includes `<asm/cpufeatures.h>` and optionally `<asm/vmxfeatures.h>`, so downstream compilation depends on those generated arrays matching the feature bit layouts.

## Risks
- Parsing is comment-format-sensitive; if header comments stop using quoted strings, entries silently disappear from generated arrays.
- Alignment math and tab-count calculations are cosmetic but brittle across unusual symbol lengths.
- Because the script removes the output file on failure, partial generation is avoided, but build errors may be non-obvious if the input format drifts.

## Test/Build Signals
- Build signal: the script exits on any command failure and cleans up `$OUT`, causing the build to fail rather than consume partial output.
- Structural signal: generated arrays are sized from macros like `NCAPINTS*32`, `NBUGINTS*32`, and `NVMXINTS*32`, tying the output to header-defined bit widths.
- Review signal: the output is deterministic text generation, so diffs in generated arrays are the primary validation method.
