# Research: sources/linux/samples/cgroup/Makefile

## Purpose
- Kbuild fragment declaring the cgroup sample user programs that should always be built.

## Important APIs/Data Structures
- `userprogs-always-y += cgroup_event_listener memcg_event_listener` registers both binaries as sample user programs.
- `userccflags += -I usr/include` adds generated UAPI headers to the include path.

## Control Flow
- Kbuild reads these assignments when building `samples/cgroup` and compiles the listed user programs.

## Dependencies
- Depends on the kernel samples build system and generated `usr/include` headers.
- The listed C files must exist in the same sample directory.

## Integration Points
- Integrates `cgroup_event_listener.c` and `memcg_event_listener.c` into the top-level samples build.

## Risks
- Missing generated headers or invoking make outside the kernel build flow can break compilation.
- Adding a new sample requires updating this list or it will not be built.

## Test/Build Signals
- Build signal is `make samples/cgroup/` producing both user binaries.
- No runtime signal exists in the Makefile itself.
