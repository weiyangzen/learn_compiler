# Research: sources/linux/arch/x86/kvm/kvm_cache_regs.h

## Purpose
This header defines the inline register-cache API for x86 KVM vCPUs. It gives fast accessors for general registers, control registers, PDPTRs, guest-mode state, and the dirty/available bookkeeping used by VMCS/VMCB-backed register caching.

## Important APIs/data structures
- Macro-generated accessors `kvm_rax_read()` through `kvm_r15_write()` directly access `vcpu->arch.regs[]`.
- Cache-state helpers include `kvm_register_is_available()`, `kvm_register_is_dirty()`, `kvm_register_mark_available()`, `kvm_register_mark_dirty()`, and `kvm_register_test_and_mark_available()`.
- Read/write helpers are `kvm_register_read_raw()`, `kvm_register_write_raw()`, `kvm_rip_read()`, `kvm_rip_write()`, `kvm_rsp_read()`, `kvm_rsp_write()`, `kvm_pdptr_read()`, `kvm_pdptr_write()`, `kvm_read_cr0_bits()`, `kvm_read_cr4_bits()`, and `kvm_read_cr3()`.
- Guest-mode helpers `enter_guest_mode()`, `leave_guest_mode()`, and `is_guest_mode()` manage `HF_GUEST_MASK` and related request bookkeeping.

## Control flow
- Callers first test whether a register is cached locally; if not, the helpers invoke `kvm_x86_call(cache_reg)` to pull it from VMCS/VMCB state.
- Writes mark registers dirty so later writeback code knows the C copy must be pushed back to hardware state.
- CR0/CR4 helpers only force caching when the caller asks about guest-owned bits, which avoids unnecessary cache fills.
- Leaving guest mode also checks `load_eoi_exitmap_pending` and converts that state into a deferred `KVM_REQ_LOAD_EOI_EXITMAP`.

## Dependencies
- Depends on `linux/kvm_host.h`, x86 control-register bit definitions, and x86 backend ops for `cache_reg`.
- Assumes `struct kvm_vcpu_arch` contains register arrays, avail/dirty bitmaps, MMU PDPTR storage, hflags, and stats fields.

## Integration points
- Used throughout x86 KVM fast paths, emulation, VM-entry/VM-exit code, nested virtualization, and APIC/EOI management.
- The guest-mode helpers couple directly to EOI exitmap loading and nested guest transitions.

## Risks
- Register caching is explicitly unsafe from interrupt context except for the PMI special case; misuse can corrupt cached state or read stale values.
- Dirty/available bookkeeping is a critical invariant. The comments define the legal bit-state matrix, and violating it will desynchronize architectural state.
- Raw helpers ignore current guest mode width, so using them in the wrong context can introduce 32-bit/64-bit semantic bugs.

## Test/build signals
- `static_assert` and `BUILD_BUG_ON()` checks validate bit-mask assumptions and bitmap capacity.
- `WARN_ON_ONCE()` guards out-of-range register access.
- The `kvm_assert_register_caching_allowed()` macro documents the concurrency contract and will fire under lockdep-enabled testing.
