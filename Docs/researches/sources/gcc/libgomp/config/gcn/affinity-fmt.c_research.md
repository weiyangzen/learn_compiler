# Research: sources/gcc/libgomp/config/gcn/affinity-fmt.c

## Purpose
This file adapts the generic affinity-formatting implementation for the AMD GCN target by overriding host-specific assumptions that do not hold on the device runtime.

## Important APIs/Data Structures
It reuses all APIs from `../../affinity-fmt.c` after locally overriding configuration macros and `fwrite`. The main local changes are `#undef HAVE_GETPID`, `#undef HAVE_GETHOSTNAME`, and mapping `fwrite` to `write`.

## Control Flow
There is no new formatter logic here. The file changes compile-time feature selection and then includes the generic implementation so host-only directives fall back to target-safe behavior.

## Dependencies
It depends on `libgomp.h`, device `write` support, and the generic affinity formatter implementation.

## Integration Points
This file is the GCN target hook that lets device builds share the host formatter code while avoiding unsupported newlib functions.

## Risks
Because behavior is inherited through textual inclusion, changes in the generic formatter can affect GCN unexpectedly. Output also goes through `write(1,...)`, so stream semantics differ from the original `stderr`-based `fwrite` path.

## Test/Build Signals
Signals include successful device compilation despite configure probes claiming `getpid`/`gethostname` exist, and correct affinity output using the generic formatting directives on GCN.
