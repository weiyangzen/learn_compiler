# Research: sources/linux/drivers/cpuidle/Makefile

## Purpose
This Makefile defines how the cpuidle framework core and the architecture/platform-specific cpuidle drivers are compiled into the kernel.

## Important APIs/Data Structures
- `obj-y += cpuidle.o driver.o governor.o sysfs.o governors/` builds the core framework and governors.
- Conditional object lines map Kconfig symbols to implementation files such as `coupled.o`, `cpuidle-haltpoll.o`, `cpuidle-arm.o`, `cpuidle-psci.o`, `cpuidle-cps.o`, `cpuidle-pseries.o`, and `cpuidle-powernv.o`.
- `ccflags-$(CONFIG_TRACE_BRANCH_PROFILING) += -DDISABLE_BRANCH_PROFILING` adds a safety build flag because branch profiling is not `noinstr` safe.

## Control Flow
- The file is purely build-time: Kconfig selections control which objects are linked.
- Hidden infrastructure symbols like `DT_IDLE_STATES` and `ARCH_NEEDS_CPU_IDLE_COUPLED` pull in helpers used by multiple drivers.

## Dependencies
- Depends on the Kconfig symbols declared in the parent and architecture-specific Kconfig files.
- Assumes source files named here provide the corresponding cpuidle framework pieces and platform drivers.

## Integration Points
- It is the bridge between cpuidle Kconfig selection and the actual source files under `drivers/cpuidle/`.
- The mapping makes it clear which drivers in the provided subset are framework core, common helpers, or architecture-specific implementations.

## Risks
- Build wiring mistakes here can silently drop a driver even if the Kconfig symbol exists.
- Hidden helper objects like `coupled.o` and DT idle-state support are cross-cutting; removing them can break multiple seemingly unrelated drivers.

## Test/Build Signals
- The strongest signal is a successful kernel build with the expected object list for the chosen architecture configuration.
- The branch-profiling flag is also a build hygiene signal for low-level idle code.
