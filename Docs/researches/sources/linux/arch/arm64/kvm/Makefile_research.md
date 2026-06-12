# Research: sources/linux/arch/arm64/kvm/Makefile

## Purpose
- Defines how the arm64 KVM module is built, including source aggregation and generated hyp constants.

## Important APIs/Data Structures
- `kvm-y` lists the core arm64 KVM object files, including `arch_timer.o`.
- `obj-$(CONFIG_KVM) += kvm.o` and `obj-$(CONFIG_KVM) += hyp/` connect the top-level KVM object and hyp subtree.
- Generated artifacts `hyp_constants.h` and `hyp-constants.s` are produced from `hyp/hyp-constants.c`.

## Control Flow
- Includes shared `virt/kvm/Makefile.kvm`, adds architecture-specific object lists, and conditionally appends optional objects for PMU, pointer auth, stage-2 ptdump, and hyp tracing.
- Builds `hyp-constants.s`, then transforms it into `hyp_constants.h`, and ensures all KVM objects depend on that generated header.

## Dependencies
- Depends on the shared KVM build system, the hyp subtree, and host-side filechk/offset generation helpers.

## Integration Points
- The object list is the authoritative map of which arm64 KVM source files are part of the built module.
- Generated hyp constants bridge host-kernel C code and EL2-side code that must share layout/offset knowledge.

## Risks
- Generated constant drift between host and hyp code would be extremely damaging; the explicit generation pipeline exists to prevent that.
- Conditional object inclusion means feature coverage depends strongly on configuration.

## Test/Build Signals
- The dependency of every KVM object on `hyp_constants.h` is a strong build-consistency mechanism.
- Warning suppressions on specific files show known compiler-noise hotspots in the KVM codebase.
