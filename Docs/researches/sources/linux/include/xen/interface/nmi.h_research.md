# Research: sources/linux/include/xen/interface/nmi.h

## Purpose
`nmi.h` defines the Xen NMI operation ABI for x86-oriented NMI reason reporting and callback registration.

## Important APIs/data structures
- `XEN_NMIREASON_io_error`, `XEN_NMIREASON_pci_serr`, and `XEN_NMIREASON_unknown` are reason bits stored in architecture shared info.
- `XENNMI_register_callback` and `XENNMI_unregister_callback` are `nmi_op` commands.
- `struct xennmi_callback` carries the guest handler address and padding.

## Control flow
A privileged caller invokes `nmi_op(XENNMI_register_callback, &callback)` to register an NMI entry point for the current VCPU. The hypervisor later reports NMI reasons through shared information and vectors to the registered handler. Teardown calls `XENNMI_unregister_callback` with no argument.

## Dependencies
The header includes `xen/interface/xen.h` for Xen ABI types and guest-handle helpers. Its semantics are explicitly tied to x86 `arch_shared_info.nmi_reason`.

## Integration points
It integrates Dom0 low-level NMI handling with Xen hypervisor NMI delivery. It is adjacent to machine-check, PCI SERR, and platform error paths that need to distinguish hardware-originated NMI causes.

## Risks
The registration is only meaningful for Dom0 VCPU0 according to the comments; other callers receive `EINVAL`. Handler addresses are raw guest addresses, so wrong setup can produce fatal low-level exceptions. Reason bits are x86-specific and should not be generalized blindly.

## Test/build signals
Compilation of Xen architecture code verifies type availability. Runtime signals are successful zero return from `nmi_op`, observed reason bits in shared info, and correct deregistration without later NMI callback entry.
