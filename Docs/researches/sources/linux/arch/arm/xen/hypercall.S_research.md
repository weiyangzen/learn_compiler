# Research: sources/linux/arch/arm/xen/hypercall.S

## Purpose
This assembly file provides the ARM ABI wrappers for Xen hypercalls. It converts standard ARM calling conventions into Xen’s `hvc`-based hypercall convention and exposes the `HYPERVISOR_*` entry points used by the ARM Xen backend.

## Important APIs/data structures
- Hypercall wrapper macros:
  - `HYPERCALL_SIMPLE`
  - `HYPERCALL0` ... `HYPERCALL5`
- Exported wrappers:
  - `HYPERVISOR_xen_version`
  - `HYPERVISOR_console_io`
  - `HYPERVISOR_grant_table_op`
  - `HYPERVISOR_sched_op`
  - `HYPERVISOR_event_channel_op`
  - `HYPERVISOR_hvm_op`
  - `HYPERVISOR_memory_op`
  - `HYPERVISOR_physdev_op`
  - `HYPERVISOR_vcpu_op`
  - `HYPERVISOR_platform_op_raw`
  - `HYPERVISOR_multicall`
  - `HYPERVISOR_vm_assist`
  - `HYPERVISOR_dm_op`
- Special wrapper:
  - `privcmd_call`
- Xen hypercall immediate `XEN_IMM 0xEA1`.

## Control flow
- For up to four arguments, wrappers load the hypercall number into `r12`, issue `hvc #0xEA1`, and return with the result in `r0`.
- The 5-argument wrapper preserves `r4`, loads the fifth parameter from the caller stack into `r4`, issues the hypercall, then restores `r4`.
- `privcmd_call` reshuffles a user-requested hypercall number and arguments into Xen’s register convention, temporarily enables kernel access to user memory with `uaccess_enable`, issues the hypercall, disables user access again, and returns the result.

## Dependencies
- ARM assembler helpers from `<asm/assembler.h>`.
- Xen hypercall numbers from `<xen/interface/xen.h>`.
- ARM virtual opcode helper `__HVC()` from `<asm/opcodes-virt.h>`.

## Integration points
- Called by ARM Xen C code through prototypes in `asm/xen/hypercall.h`.
- Supports both in-kernel Xen operations and user-triggered privileged command hypercalls.

## Risks
- ABI mismatch here breaks every Xen hypercall on ARM.
- `privcmd_call` temporarily enables kernel access to user memory; that sequence must remain tightly scoped and architecture-correct.

## Test/build signals
- Assembly/link success and correct Xen guest operation are the practical signals.
- Failures would manifest as broad Xen boot/runtime breakage rather than localized faults.
