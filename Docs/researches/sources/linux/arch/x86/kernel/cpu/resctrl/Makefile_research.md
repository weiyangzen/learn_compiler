# Research: sources/linux/arch/x86/kernel/cpu/resctrl/Makefile

## Purpose
This Makefile selects which x86 resctrl implementation objects are compiled for the kernel and carries the special include-path tweak required for tracepoint generation in pseudo-lock support.

## Important APIs/data structures
- Object lists:
  - `core.o rdtgroup.o monitor.o ctrlmondata.o` under `CONFIG_X86_CPU_RESCTRL`
  - `intel_aet.o` under `CONFIG_X86_CPU_RESCTRL_INTEL_AET`
  - `pseudo_lock.o` under `CONFIG_RESCTRL_FS_PSEUDO_LOCK`
- `CFLAGS_pseudo_lock.o = -I$(src)` to make `define_trace.h` recursive include resolution work.

## Control flow
There is no runtime control flow. Kbuild includes objects based on Kconfig symbols and applies the per-object compiler flag for `pseudo_lock.o`.

## Dependencies
- Kernel Kbuild system.
- Kconfig symbols for resctrl, Intel AET, and pseudo-lock support.

## Integration points
- Controls whether the resctrl core, monitoring, control-path, telemetry, and pseudo-locking code participates in the build.
- The special CFLAGS entry is tied specifically to `pseudo_lock_trace.h`/`define_trace.h`.

## Risks
- Missing an object here silently drops functionality.
- The pseudo-lock trace include path is easy to break during refactors because it depends on trace header generation semantics rather than normal include layout.

## Test/build signals
- Primary signal is build composition: enabled configs must link the expected resctrl objects.
- Tracepoint build failures would surface quickly if `CFLAGS_pseudo_lock.o` were removed or paths changed.
