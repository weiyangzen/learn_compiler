# Research: sources/linux/arch/powerpc/tools/ftrace_check.sh

## Purpose
This post-link validation script ensures a PowerPC kernel with function tracing keeps `ftrace_caller` and the end-of-text trampoline within branchable range from the relevant text anchors.

## Important APIs/data structures
- Required arguments:
  - path to `nm`
  - path to `vmlinux`
- Symbol lookups:
  - `_stext`
  - `ftrace_caller`
  - `ftrace_tramp_text`
- Numeric thresholds:
  - `32MiB` maximum from `_stext` to `ftrace_caller`
  - `64MiB` maximum from `ftrace_caller` to `ftrace_tramp_text`
- Uses `bc` to compute hexadecimal address differences.

## Control flow
- Validates argument count.
- Extracts symbol addresses from `nm`, normalizes to uppercase hex, and computes deltas.
- Fails if `ftrace_caller` lies beyond 32 MiB from `_stext`.
- Fails if kernel text extends beyond 64 MiB from `ftrace_caller` to the final ftrace trampoline.

## Dependencies
- `nm`, `grep`, `cut`, `tr`, `bc`, `printf`.
- Assumes symbol names exist and the kernel uses branch-distance constraints encoded in the script.

## Integration points
- Runs as a build-time sanity check for PowerPC function tracer configurations.
- Complements the out-of-line stub generator by confirming layout still satisfies branch reachability.

## Risks
- Uses exact symbol-name matches; renamed linker symbols would break it.
- The hardcoded distance assumptions are architecture-specific and must track branch model expectations.

## Test/build signals
- Pass signal: exits `0`.
- Fail signal: prints explicit ERROR messages suggesting reducing kernel text size or disabling `CONFIG_FUNCTION_TRACER`.
