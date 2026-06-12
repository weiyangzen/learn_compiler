# Research: sources/linux/arch/powerpc/kernel/trace/Makefile

## Purpose
Selects the PowerPC tracing backend objects to build and disables inappropriate compiler instrumentation for the sensitive ftrace implementation files.

## Important APIs/data structures
- Object selection:
  `obj32-y += ftrace.o ftrace_entry.o`
  `obj64-y += ftrace_64_pg.o ftrace_64_pg_entry.o` or `ftrace.o ftrace_entry.o`
- Trace clock object:
  `obj-$(CONFIG_TRACING) += trace_clock.o`
- Instrumentation suppression:
  removes `$(CC_FLAGS_FTRACE)` from tracer objects and disables GCOV/KCOV/KCSAN/UBSAN on ftrace sources.

## Control flow
- When `CONFIG_FUNCTION_TRACER` is enabled, the makefile chooses 32-bit or 64-bit tracing backends.
- On 64-bit, the backend depends on whether the kernel uses `-mprofile-kernel` / patchable function entry; if neither is active it builds the page-granular `ftrace_64_pg` backend, otherwise it uses the shared `ftrace.c` backend.
- It always disables extra instrumentation on core ftrace implementation objects because those files patch and trace code themselves.

## Dependencies
- Kconfig symbols such as `CONFIG_FUNCTION_TRACER`, `CONFIG_MPROFILE_KERNEL`, `CONFIG_ARCH_USING_PATCHABLE_FUNCTION_ENTRY`, `CONFIG_TRACING`, `CONFIG_PPC64`, and `CONFIG_PPC32`.

## Integration points
- Determines which tracing implementation files back the PowerPC ftrace runtime.
- Protects low-level patching code from recursive tracing or sanitizer side effects.

## Risks
- Wrong object selection would mismatch runtime assumptions in the assembly stubs and code patching logic.
- Re-enabling sanitizers or code coverage on ftrace objects could break instruction layout and tracing recursion assumptions.

## Test/build signals
- Build signals:
  object lists and instrumentation flags are the key outputs.
- Useful validation:
  builds across 32-bit, 64-bit, patchable-function-entry, and `-mprofile-kernel` configurations plus runtime function tracing enablement.
