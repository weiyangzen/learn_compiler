# Research: sources/linux/arch/x86/kernel/cpu/Makefile

## Purpose
This Makefile defines how the x86 CPU support subtree is built. It selects CPU vendor files, feature helpers, virtualization guest support, subdirectories, instrumentation exceptions, and the generated `capflags.c` target.

## Important APIs/Data Structures
- Object lists such as `obj-y`, `obj-$(CONFIG_CPU_SUP_AMD)`, `obj-$(CONFIG_BHYVE_GUEST)`, and `obj-$(CONFIG_ACRN_GUEST)`.
- Instrumentation control variables: `CFLAGS_REMOVE_common.o`, `KCOV_INSTRUMENT_common.o`, `KMSAN_SANITIZE_common.o`, `KCSAN_SANITIZE_common.o`.
- Generated target rule for `$(obj)/capflags.c` using `mkcapflags.sh`.

## Control Flow
During kernel build, Kbuild evaluates config-dependent object lists and includes the appropriate source files for CPU vendors, hypervisors, MCE/MTRR/microcode/resctrl/sgx subdirectories, and helpers like `aperfmperf.o`. It also removes problematic tracing/sanitizer instrumentation from early CPU boot files that would otherwise hang startup. Finally it generates `capflags.c` from cpufeature header inputs using the shell script rule.

## Dependencies
- Kbuild infrastructure and shell environment.
- Feature definition headers `arch/x86/include/asm/cpufeatures.h` and `vmxfeatures.h`.
- Source files in this directory and subdirectories such as `mce/`, `mtrr/`, `microcode/`, `resctrl/`, and `sgx/`.

## Integration Points
- Determines whether files like `amd.o`, `amd_cache_disable.o`, `aperfmperf.o`, `acrn.o`, and `bhyve.o` are compiled into the kernel.
- Controls instrumentation policy for sensitive early CPU code.
- Generates `capflags.c`, which is later compiled as part of x86 CPU feature presentation.

## Risks
- Wrong object selection or instrumentation settings can cause subtle early-boot hangs rather than normal build failures.
- The conditional `amd_cache_disable.o` inclusion depends on both `CONFIG_AMD_NB` and `CONFIG_SYSFS`; misconfigurations silently remove sysfs functionality.

## Test/Build Signals
- Primary signal is successful Kbuild evaluation and compilation of the selected object set.
- Secondary signals are absence of early-boot hangs caused by tracing/sanitizer instrumentation and successful generation of `capflags.c`.
