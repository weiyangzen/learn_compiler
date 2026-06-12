# Research: sources/linux/include/linux/hypervisor.h

## Purpose
This header provides a small generic hypervisor support layer for pinning virtual CPUs and detecting environments with isolated PCI functions.

## Important APIs/Data Structures
`hypervisor_pin_vcpu(int cpu)` calls the x86 platform hypervisor hook when `CONFIG_X86` is enabled and is a no-op elsewhere. `jailhouse_paravirt()` is available through either x86 headers or an OF compatible-node probe on non-x86. `hypervisor_isolated_pci_functions()` returns true for s390, LoongArch, or Jailhouse paravirtualized cells.

## Control Flow
Architecture-specific branches select the implementation. Callers can pin a vCPU on x86 through `x86_platform.hyper.pin_vcpu()`. Isolated PCI detection first checks compile-time architecture config for s390 and LoongArch, then falls back to Jailhouse detection.

## Dependencies
On x86 it includes `asm/jailhouse_para.h` and `asm/x86_init.h`. On other architectures it includes `linux/of.h`. It uses `IS_ENABLED()` for architecture config checks.

## Integration Points
It integrates with architecture hypervisor initialization, Jailhouse paravirtualization detection, and PCI code that needs to know whether functions are isolated by the hypervisor.

## Risks
The include guard spelling is `__LINUX_HYPEVISOR_H`, matching the file but missing an `R`; changing it would be churn for no behavior gain. Non-x86 `jailhouse_paravirt()` performs an OF node lookup and callers should treat it as environment detection, not a persistent reference. vCPU pinning is a no-op outside x86.

## Test/Build Signals
Build on x86 and non-x86 architectures. Runtime signals include correct Jailhouse detection from OF nodes, true isolated PCI reporting on s390/LoongArch, and x86 hypervisor pin hook invocation where supported.
