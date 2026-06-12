# Research: sources/linux/tools/tracing/Makefile

## Purpose
This top-level tracing-tools Makefile dispatches build, install, and clean targets to the `latency` and `rtla` subdirectories. It provides a single entry point for the tracing tools in this source subset.

## Important APIs/Data Structures
The Makefile includes `../scripts/Makefile.include` and uses its `$(call descend,dir[,target])` helper. Public phony targets are `all`, `clean`, `install`, `latency`, `latency_install`, `latency_clean`, `rtla`, `rtla_install`, and `rtla_clean`.

## Control Flow
`all` depends on `latency rtla`. `install` depends on both subtool install targets. `clean` depends on both subtool clean targets. Each leaf target calls `descend` into the matching subdirectory, optionally passing `install` or `clean`.

## Dependencies
It depends on the kernel tools build make infrastructure, especially `tools/scripts/Makefile.include`, and on valid Makefiles in `tools/tracing/latency` and `tools/tracing/rtla`.

## Integration Points
This file is the integration point between external invocations such as `make -C tools/tracing` and the two requested tracing tool families. It passes control into subdirectory Makefiles that perform feature probing, compilation, installation, and cleanup.

## Risks
The Makefile has no dependency checks of its own; failures surface in subdirectories. Any change to `descend` semantics or subdirectory names breaks all targets. Parallel build behavior is delegated to the included infrastructure.

## Test/Build Signals
Useful signals are `make -C tools/tracing`, `make -C tools/tracing latency`, `make -C tools/tracing rtla`, and matching `install`/`clean` targets. Build failures indicate missing subdirectory dependencies or feature checks rather than logic in this file.
