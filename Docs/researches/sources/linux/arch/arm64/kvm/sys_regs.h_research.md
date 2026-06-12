# Research: sources/linux/arch/arm64/kvm/sys_regs.h

## Purpose
This header defines the local abstraction layer for arm64 KVM sysreg virtualization. It provides decode/encode helpers, descriptor and trap parameter structures, visibility flags, descriptor search helpers, small generic handlers/reset helpers, and the exported prototypes used by the `.c` implementation and related KVM/VGIC code.

## Important APIs/data structures
- `struct sys_reg_params`: normalized representation of a trapped sysreg access with encoding fields, transfer value, and write/read direction.
- `struct sys_reg_desc`: descriptor entry describing one architected register, including:
  `name`, `aarch32_map`, encoding tuple, trap callback, reset callback, backing store index, constant/write-mask `val`, userspace get/set callbacks, and optional visibility callback.
- Visibility flags:
  `REG_HIDDEN`, `REG_RAZ`, `REG_USER_WI`.
- Encoding helpers:
  `reg_to_encoding()`, `encoding_to_params()`, `esr_sys64_to_params()`, `esr_cp1x_32_to_params()`, `in_feat_id_space()`.
- Generic helpers:
  `print_sys_reg_msg()`, `print_sys_reg_instr()`, `ignore_write()`, `read_zero()`, `reset_unknown()`, `reset_val()`, `sysreg_visibility()`, `sysreg_hidden()`, `sysreg_visible_as_raz()`, `sysreg_user_write_ignore()`.
- Lookup helpers:
  `cmp_sys_reg()`, `match_sys_reg()`, `find_reg()`, `get_reg_by_id()`.
- Public prototypes:
  `kvm_arm_sys_reg_get_reg()`, `kvm_arm_sys_reg_set_reg()`, `kvm_sys_reg_get_user()`, `kvm_sys_reg_set_user()`, `triage_sysreg_trap()`, `kvm_finalize_sys_regs()`.

## Control flow
- Decode helpers convert ESR fields or KVM one-reg IDs into `sys_reg_params`/raw encodings before table lookup.
- Table lookup flow is based on sorting by `(Op0, Op1, CRn, CRm, Op2)` and binary search via `find_reg()`.
- Visibility helpers let runtime feature state override whether a descriptor is hidden, reads-as-zero, or ignores userspace writes before the implementation touches backing state.
- The generic reset helpers assume descriptors have a valid `.reg` index and either seed a known reset value or a sentinel unknown pattern into the vCPU sysreg array.

## Dependencies
- `linux/bsearch.h` for `__inline_bsearch`.
- The header relies on arm64/KVM macros and types defined elsewhere, such as `sys_reg()`, `sys_reg_Op*()`, `struct kvm_vcpu`, `enum vcpu_sysreg`, `NR_SYS_REGS`, and `__vcpu_assign_sys_reg()`.

## Integration points
- `sys_regs.c` is the main consumer and fills large descriptor tables using macros like `SYS_DESC()` and `CP15_SYS_DESC()`.
- `trace_handle_exit.h` includes this header because one tracepoint logs `struct sys_reg_params` and `struct sys_reg_desc`.
- VGIC sysreg handling modules reuse the same descriptor model and exported userspace helpers.

## Risks
- The binary-search helpers assume descriptor tables remain sorted by encoding. Table maintenance errors will break dispatch silently.
- Visibility semantics are split across flags and callbacks; misunderstanding `REG_RAZ` vs `REG_USER_WI` vs `REG_HIDDEN` can cause inconsistent guest/userspace behavior.
- `reset_unknown()` uses a sentinel pattern intentionally; code that assumes architecturally meaningful reset defaults will be wrong if it skips dedicated reset hooks.

## Test/build signals
- Build signal: many compilation units depend on the structure layout and macros in this header, so breakage here fans out broadly across arm64 KVM.
- Runtime signal: any trapped sysreg access or `KVM_GET/SET_ONE_REG` call depends on correct encoding/lookup helpers from this header.
- Debug signal: `print_sys_reg_msg()` shapes unsupported-access diagnostics, which are useful when adding new descriptor entries.
