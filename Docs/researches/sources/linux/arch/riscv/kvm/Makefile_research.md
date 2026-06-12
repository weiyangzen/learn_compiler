# Research: sources/linux/arch/riscv/kvm/Makefile

## Purpose
Defines the RISC-V KVM object graph and local compiler include path for building the architecture backend.

## Important APIs/Data Structures
- `ccflags-y += -I $(src)`: makes local headers like `trace.h` directly includable.
- `obj-$(CONFIG_KVM) += kvm.o`: aggregates all RISC-V KVM objects into `kvm.o`.
- `kvm-y` / `kvm-$(CONFIG_...)` object lists: declares the architecture backend composition.

## Control Flow
- Includes `virt/kvm/Makefile.kvm` first to inherit common KVM build rules.
- When `CONFIG_KVM` is enabled, the listed objects are linked into the architecture module/built-in object.
- PMU and SBI v0.1 support add optional files through config-dependent variables.

## Dependencies
- Depends on `CONFIG_KVM` and other config symbols such as `CONFIG_RISCV_PMU_SBI` and `CONFIG_RISCV_SBI_V01`.
- Depends on the listed sources exporting the expected symbols to satisfy cross-file calls.

## Integration Points
- Defines the local subset of the full RISC-V KVM implementation this work item examines.
- The alphabetical object list documents major subsystems: AIA, G-stage, ISA policy, MMU/TLB, VCPU core, SBI, timer, vector, VMID, and VM support.

## Risks
- Ordering mistakes or missing objects can cause subtle unresolved references or omitted functionality.
- Because many call chains cross files, stale build lists quickly break integration.

## Test/Build Signals
- Successful `CONFIG_KVM` linking is the main signal.
- Optional object inclusion gives clear build coverage for PMU and legacy SBI features.
