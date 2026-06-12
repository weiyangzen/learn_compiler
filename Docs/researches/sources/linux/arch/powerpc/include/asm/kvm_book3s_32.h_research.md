# Research: sources/linux/arch/powerpc/include/asm/kvm_book3s_32.h

## Purpose
Provides the compact 32-bit Book3S specialization used by the broader Book3S KVM layer. It mainly supplies shadow-vCPU access helpers and hash-MMU bit definitions relevant to 32-bit guests.

## Important APIs/Data Structures
The only executable helpers are `svcpu_get()` and `svcpu_put()`, which expose the `shadow_vcpu` pointer stored in `vcpu->arch`. The rest of the file defines 32-bit hash translation constants such as `PTE_SIZE`, `SR_INVALID`, `PTE_V`, `PTE_R`, `ESID_MASK`, `VSID_MASK`, and `VPN_SHIFT`.

## Control Flow
Runtime control flow is intentionally tiny: Book3S PR code grabs the shadow vCPU with `svcpu_get()`, uses the constants for segment/page decoding, and `svcpu_put()` becomes a no-op. The real control flow lives in higher-level Book3S sources that consume these definitions.

## Dependencies
Dependencies are implicit rather than included locally: callers need `struct kvm_vcpu`, `struct kvmppc_book3s_shadow_vcpu`, and Book3S 32-bit configuration. The header is meant to be included from `kvm_book3s.h` after the broader type universe already exists.

## Integration Points
Its integration role is to parameterize common Book3S KVM code for 32-bit guests without polluting the 64-bit path. Shadow-vCPU handling and page-table bit interpretation both rely on this specialization.

## Risks
The main risk is stale bit definitions or assuming 32-bit shadow-vCPU behavior matches the 64-bit preemption-based path. Because `svcpu_put()` is empty here, code that relies on symmetric acquire/release semantics across both widths can become subtly wrong.

## Test/Build Signals
Build signals come from 32-bit Book3S KVM configurations and any source that includes `kvm_book3s.h`. Runtime validation should focus on PR-style 32-bit guests, segment-register translation, and shadow-vCPU register propagation.
