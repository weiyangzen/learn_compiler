# Research: sources/linux/arch/x86/kernel/msr.c

## Purpose
This file implements the x86 `/dev/cpu/<n>/msr` character device. It allows privileged userspace to read and write model-specific registers on specific CPUs, with lockdown checks, a configurable write policy, and CPU-hotplug-managed device creation.

## Important APIs/data structures
- File operations:
  - `msr_open()`
  - `msr_read()`
  - `msr_write()`
  - `msr_ioctl()`
- Write policy:
  - `enum allow_write_msrs`
  - `filter_write()`
  - module parameter callbacks `set_allow_writes()` / `get_allow_writes()`
- Device/class lifecycle:
  - `msr_device_create()`
  - `msr_device_destroy()`
  - `msr_init()`
  - `msr_exit()`
- `msr_class` and `msr_devnode()` define device naming and `/dev/cpu/<n>/msr` layout.

## Control flow
Module init registers the major device range, creates the `msr` class, and installs a CPU-hotplug state so an MSR device appears for each online CPU and is removed on offline. `msr_open()` verifies `CAP_SYS_RAWIO`, CPU validity/online state, and CPU support for the MSR feature. Reads and writes use the current file offset as the MSR number and transfer data in 8-byte chunks, repeatedly invoking `rdmsr_safe_on_cpu()` or `wrmsr_safe_on_cpu()` on the targeted CPU. Writes first pass through kernel lockdown and `filter_write()`, which can deny writes entirely or ratelimit warning/tainting of unrecognized MSR writes. The ioctl path provides batched register-array read/write operations for `X86_IOC_RDMSR_REGS` and `X86_IOC_WRMSR_REGS`.

## Dependencies
- x86 MSR access helpers and CPU feature detection.
- Character-device, class, and CPU hotplug infrastructure.
- Security lockdown hook `security_locked_down(LOCKDOWN_MSR)`.
- Kernel tainting for out-of-spec writes.

## Integration points
- Exposes a long-standing userspace ABI for low-level tools such as `msr-tools`.
- Hotplug integration ensures the device tree matches CPU online state.
- Lockdown and capability checks integrate with kernel security policy.

## Risks
- This device gives raw hardware register access; incorrect writes can destabilize the system or violate platform assumptions.
- The driver intentionally taints the kernel on writes to unrecognized MSRs, reflecting the support burden.
- `allow_writes` only gates policy at this layer; it does not validate semantic safety of individual MSRs.

## Test/build signals
- Module insertion should create `/dev/cpu/<cpu>/msr` nodes for online CPUs.
- Read/write and ioctl operations against known-safe MSRs are the main runtime validation path.
- Lockdown mode and `allow_writes` module parameter changes should alter write behavior predictably.
