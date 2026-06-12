# Research: sources/linux/arch/s390/kvm/gaccess.h

## Purpose
`gaccess.h` publishes the guest-memory access API for s390 KVM. It includes lowcore-specific helpers, real/effective-address conversion helpers, the public keyed/unkeyed read-write interfaces, and the shadow-fault/IPTE-lock entry points used by other s390 KVM subsystems.

## Important APIs/Data Structures
- Address conversion helpers: `_kvm_s390_real_to_abs()`, `kvm_s390_real_to_abs()`, `_kvm_s390_logical_to_effective()`, `kvm_s390_logical_to_effective()`.
- Lowcore helpers: `put_guest_lc`, `write_guest_lc()`, `read_guest_lc()`.
- Public access API: `access_guest_with_key()`, `access_guest_abs_with_key()`, `access_guest_real()`, `write_guest*()`, `read_guest*()`, and `read_guest_instr()`.
- Translation/check API: `guest_translate_address_with_key()`, `check_gva_range()`, `check_gpa_range()`, `kvm_s390_check_low_addr_prot_real()`.
- Shadow support: `union mvpg_pei` and `gaccess_shadow_fault()`.
- Coordination API: `ipte_lock()`, `ipte_unlock()`, `ipte_lock_held()`.

## Control Flow
- The header standardizes access flow in layers. Inline wrappers select the correct access mode (`GACC_FETCH`, `GACC_STORE`, `GACC_IFETCH`) and source the access key either from the caller or from the guest PSW.
- Lowcore helpers bypass normal DAT/key protection assumptions by directly translating guest real lowcore offsets through the current prefix.
- Absolute-access wrappers go straight to KVM guest-memory helpers, while logical/real-space wrappers route into `gaccess.c` to perform translation and protection checks first.
- `read_guest_instr()` intentionally forces instruction-fetch semantics so home-space or access-register contexts are handled correctly for opcode fetches.

## Dependencies
- KVM core types plus `uaccess` and `ptrace` support.
- `kvm-s390.h` for prefix access and guest-debug state.
- `gaccess.c` provides the implementation of the non-inline declarations.

## Integration Points
- `intercept.c`, `diag.c`, and `guestdbg.c` use these wrappers to read or write guest state without duplicating DAT/protection logic.
- The shadow-fault interface is used when emulation or VSIE walks encounter addresses backed by shadow gmapped state.
- IPTE locking is exposed here because both translation-only callers and actual access callers may need the same synchronization contract.

## Risks
- The API deliberately mixes nullifying logical accesses with partially side-effecting absolute/real-space helpers; callers need to know which guarantee they require.
- Lowcore helpers are only valid for lowcore ranges, and the comments explicitly note that misuse is undefined.
- The wrapper-heavy design hides complexity, so misuse can happen if callers assume all helpers enforce the same protection or translation behavior.

## Test/Build Signals
- The header documents semantic guarantees in detail, especially around nullification and partial-copy behavior, which is a strong contract signal for emulation code.
- Build confidence comes from broad inclusion across s390 KVM sources and from enum/prototype consistency with `gaccess.c`.
- No tests are embedded here; validation is by successful integration with intercept, debug, and translation users.
