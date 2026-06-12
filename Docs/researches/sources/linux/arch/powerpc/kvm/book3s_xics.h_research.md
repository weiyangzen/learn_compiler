# Research: sources/linux/arch/powerpc/kvm/book3s_xics.h

## Purpose
This header defines the core data structures, constants, lookup helpers, and real-mode function prototypes for the Book3S XICS interrupt-controller implementation. It is the shared contract between `book3s_xics.c` and any assembly/real-mode code that needs to manipulate XICS state.

## Important APIs/Data Structures
- Topology/constants:
  - `KVMPPC_XICS_MAX_ICS_ID`
  - `KVMPPC_XICS_ICS_SHIFT`
  - `KVMPPC_XICS_IRQ_PER_ICS`
  - `KVMPPC_XICS_FIRST_IRQ`
  - `MASKED`, `PQ_PRESENTED`, `PQ_QUEUED`
- State objects:
  - `struct ics_irq_state`
  - `union kvmppc_icp_state`
  - `struct kvmppc_icp`
  - `struct kvmppc_ics`
  - `struct kvmppc_xics`
- Inline lookup helpers:
  - `kvmppc_xics_find_server()`
  - `kvmppc_xics_find_ics()`
- Real-mode helper prototypes:
  - `xics_rm_h_xirr()`
  - `xics_rm_h_xirr_x()`
  - `xics_rm_h_ipi()`
  - `xics_rm_h_cppr()`
  - `xics_rm_h_eoi()`

## Control Flow
- This file has no executable control flow of its own beyond two inline helpers:
  - `kvmppc_xics_find_server()` linearly scans VM vCPUs for an ICP whose `server_num` matches.
  - `kvmppc_xics_find_ics()` derives the ICS block number and source index from an IRQ number and returns the matching `struct kvmppc_ics *`.
- The rest of the file defines the state layout consumed by `book3s_xics.c` and real-mode code.

## Dependencies
- Guarded entirely by `CONFIG_KVM_XICS`.
- Depends on KVM core types such as `struct kvm` and `struct kvm_vcpu` from the including translation unit.
- Encodes assumptions used by both C and low-level code, especially the packed/bitfield interpretation of `union kvmppc_icp_state`.

## Integration Points
- `book3s_xics.c` uses these structures as its primary in-memory model for interrupt sources and presenters.
- Real-mode XICS handlers use the declared prototypes and state layout to complete or defer guest hypercalls.
- The KVM vCPU arch state stores `struct kvmppc_icp *`, making this header part of the VM/vCPU ABI inside the PowerPC KVM implementation.

## Risks
- `kvmppc_xics_find_server()` is an O(number of vCPUs) lookup, so every delivery path that uses it inherits that scaling cost.
- `union kvmppc_icp_state` uses bitfields packed into an atomic raw word; any layout misunderstanding between compiler, architecture assumptions, and compare-and-swap users would break delivery semantics badly.
- Because the header defines shared layout for multiple execution contexts, even seemingly small field changes have broad blast radius across C and real-mode paths.

## Test/Build Signals
- Build-time success depends on all XICS users agreeing on these definitions under `CONFIG_KVM_XICS`.
- Runtime correctness is indirectly signaled by successful ICS/ICP lookup, stable interrupt delivery semantics, and correct save/restore of XICS state in the C implementation.
- If structure or constant mismatches arise, failures show up quickly as broken interrupt routing rather than subtle performance-only issues.
