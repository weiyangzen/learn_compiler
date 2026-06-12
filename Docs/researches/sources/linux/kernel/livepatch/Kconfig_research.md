# Research: sources/linux/kernel/livepatch/Kconfig

## Purpose
`livepatch/Kconfig` defines the configuration gates for kernel live patching and klp-build support. It describes architecture capability flags and the user-visible `LIVEPATCH` option.

## Important APIs and Data Structures
- `HAVE_LIVEPATCH`: architecture capability indicating support for kernel live patching.
- `LIVEPATCH`: user-visible boolean enabling livepatch infrastructure.
- `HAVE_KLP_BUILD`: architecture capability indicating klp-build support.
- `KLP_BUILD`: defaults to enabled when livepatch and architecture klp-build support are present, and selects `OBJTOOL`.

## Control Flow
Kconfig dependency resolution determines whether livepatch code is built. `LIVEPATCH` requires dynamic ftrace with registers or args, modules, sysfs, full kallsyms, architecture support, and no `TRIM_UNUSED_KSYMS`. `KLP_BUILD` is automatically enabled when dependencies are satisfied.

## Dependencies
Livepatch depends on `DYNAMIC_FTRACE_WITH_REGS || DYNAMIC_FTRACE_WITH_ARGS`, `MODULES`, `SYSFS`, `KALLSYMS_ALL`, `HAVE_LIVEPATCH`, and `!TRIM_UNUSED_KSYMS`. KLP build support depends on `LIVEPATCH && HAVE_KLP_BUILD` and selects `OBJTOOL`.

## Integration Points
- Controls whether `kernel/livepatch/Makefile` builds `livepatch.o`.
- Enables the infrastructure used by live patch modules to redirect calls to patched function implementations.
- Ties livepatch availability to ftrace, modules, sysfs, and kallsyms, all of which are required by runtime patch management.

## Risks
- Missing `KALLSYMS_ALL`, sysfs, or module support disables livepatch even if architecture support exists.
- `TRIM_UNUSED_KSYMS` is incompatible because livepatch needs symbol availability.
- Architecture Kconfig must correctly select `HAVE_LIVEPATCH` or users will not see the option.

## Test/Build Signals
- Kconfig tests should confirm `LIVEPATCH` appears only when all dependencies are satisfied.
- Build with `CONFIG_LIVEPATCH=y` should include the livepatch object list from the Makefile.
- Enabling `KLP_BUILD` should select `OBJTOOL` when architecture support exists.
