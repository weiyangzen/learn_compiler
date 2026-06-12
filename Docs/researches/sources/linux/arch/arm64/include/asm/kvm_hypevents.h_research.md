# Research: sources/linux/arch/arm64/include/asm/kvm_hypevents.h

## Purpose
Defines the small set of arm64 KVM hypervisor trace events and the enum used to classify host/hypervisor/guest entry and exit reasons in nVHE tracing.

## Important APIs/Data Structures
Important items are `enum hyp_enter_exit_reason` and the `HYP_EVENT()` declarations for `hyp_enter`, `hyp_exit`, and `selftest`, each with its field schema, assignment logic, and printk-style formatting.

## Control Flow
The file is a declarative event list. Each `HYP_EVENT` instance specifies the arguments captured from the caller, the fields stored in the remote event record, and the formatting string used by tracing consumers. `hyp_enter` and `hyp_exit` derive a vCPU identifier from `host_ctxt`, while `selftest` just records a supplied ID.

## Dependencies
Depends on the tracing macro environment established by the includer and on `nvhe/trace.h` when building the nVHE hypervisor.

## Integration Points
Consumed by `kvm_define_hypevents.h` and remote-event tracing support to generate actual metadata and section contents for KVM hypervisor tracing.

## Risks
Event schemas must stay synchronized with readers and formatters. Incorrect field definitions or reason-enum drift can make traces misleading when debugging guest-entry failures or hyp panics.

## Test/Build Signals
Signals are successful tracing-enabled builds and runtime traces showing plausible enter/exit reasons and vCPU identifiers for hyp transitions.
