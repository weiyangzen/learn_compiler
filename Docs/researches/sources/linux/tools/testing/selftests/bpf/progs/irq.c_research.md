# Research: sources/linux/tools/testing/selftests/bpf/progs/irq.c
## Purpose
This file is a focused Linux BPF selftest source for verifier tracking of local IRQ save/restore regions and invalid sleepable operations while IRQs are disabled. It stays within the selftests/BPF fixture style: small BPF programs, BTF-shaped data structures, and verifier annotations are used to encode expected kernel behavior.

## Important APIs/Data Structures
- Includes: `<vmlinux.h>`, `<bpf/bpf_helpers.h>`, `"bpf_misc.h"`, `"bpf_experimental.h"`.
- Local/declared structs: `bpf_res_spin_lock`, `bpf_iter_num`.
- Globals/data symbols: `irq_save_bad_arg`, `irq_restore_bad_arg`, `irq_restore_missing_2`, `irq_restore_missing_3`, `irq_restore_missing_3_minus_2`, `irq_restore_missing_1_subprog`, `irq_restore_missing_2_subprog`, `irq_restore_missing_3_subprog`, `irq_restore_missing_3_minus_2_subprog`, `irq_balance`, `irq_balance_n`, `irq_balance_subprog`, `irq_sleepable_helper`, `irq_sleepable_kfunc`, `__noinline`, `irq_global_subprog`, `irq_restore_ooo`, `irq_restore_ooo_3`, `irq_restore_3_subprog`, `irq_restore_4_subprog` and more.
- Kfunc/ksym externs:
- `void bpf_local_irq_save(unsigned long *) __weak __ksym`
- `void bpf_local_irq_restore(unsigned long *) __weak __ksym`
- `int bpf_copy_from_user_str(void *dst, u32 dst__sz, const void *unsafe_ptr__ign, u64 flags) __weak __ksym`
- BPF helper/kfunc calls observed: `bpf_local_irq_save`, `bpf_local_irq_restore`, `bpf_copy_from_user_str`, `bpf_copy_from_user`, `bpf_iter_num_new`, `bpf_obj_new`, `bpf_obj_drop`, `bpf_printk`, `bpf_res_spin_lock_irqsave`, `bpf_res_spin_unlock_irqrestore`.

## Control Flow
- Program entry is organized by SEC annotations: `.data.A`, `.data.B`, `?tc`, `?syscall`, `license`.
- Iterator paths allocate or receive iterator state, advance with `*_next`, and rely on explicit or cleanup destruction where required.
- Packet/socket-facing paths read context fields, consult maps or kfuncs, and return BPF action/status values.
- Notable functions/programs:
- `irq_save_bad_arg [SEC("?tc")]`
- `irq_restore_bad_arg [SEC("?tc")]`
- `irq_restore_missing_2 [SEC("?tc")]`
- `irq_restore_missing_3 [SEC("?tc")]`
- `irq_restore_missing_3_minus_2 [SEC("?tc")]`
- `local_irq_save`
- `local_irq_restore`
- `irq_restore_missing_1_subprog [SEC("?tc")]`
- `irq_restore_missing_2_subprog [SEC("?tc")]`
- `irq_restore_missing_3_subprog [SEC("?tc")]`
- `irq_restore_missing_3_minus_2_subprog [SEC("?tc")]`
- `irq_balance [SEC("?tc")]`
- `irq_balance_n [SEC("?tc")]`
- `local_irq_balance`
- `local_irq_balance_n`
- `irq_balance_subprog [SEC("?tc")]`
- `irq_sleepable_helper [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `irq_sleepable_kfunc [SEC("?fentry.s/" SYS_PREFIX "sys_getpgid")]`
- `global_local_irq_balance`
- `irq_global_subprog [SEC("?tc")]`
- `irq_restore_ooo [SEC("?tc")]`
- `irq_restore_ooo_3 [SEC("?tc")]`
- `local_irq_save_3`
- `irq_restore_3_subprog [SEC("?tc")]`
- `irq_restore_4_subprog [SEC("?tc")]`
- `irq_restore_ooo_3_subprog [SEC("?tc")]`
- `irq_restore_invalid [SEC("?tc")]`
- `irq_save_invalid [SEC("?tc")]`
- `irq_restore_iter [SEC("?tc")]`
- `irq_save_iter [SEC("?tc")]`
- Additional entries omitted from this compact report: 9.

## Dependencies
- Depends on kernel BTF types from vmlinux.h, libbpf helper/SEC macros, experimental open-coded iterator or kptr helpers, selftest verifier annotation macros.
- Load-time availability of the listed ksyms/kfuncs is part of the test precondition.
- Header dependencies are intentionally local to the listed source context; no full-project assumptions are needed for this report.

## Integration Points
- Loaded by the BPF selftest harness as an eBPF object with libbpf using its SEC section names.
- Global variables expose control knobs or counters through the BPF skeleton data sections.
- Kernel kfunc/ksym resolution is required at load time for declared externs.

## Risks
- Expected verifier failures are part of the contract; changing code shape, section names, or messages can invalidate the harness even if C still compiles.
- Iterator objects must remain stack-backed, initialized before next/destroy, and destroyed exactly along all verifier-visible paths.

## Test/Build Signals
- Source length: 566 lines.
- SEC sections: `.data.A`, `.data.B`, `?tc`, `?syscall`, `license`.
- Annotation profile: mixed verifier fixture with 6 success annotation(s), 27 expected failure annotation(s), and 0 explicit retval check(s).
- Verifier/test attributes present: `__success`, `__failure`, `__weak`, `__hidden`.
- Verifier log fragments encoded in source:
- `arg#0 doesn't point to an irq flag on stack`
- `BPF_EXIT instruction in main prog cannot be used inside bpf_local_irq_save-ed region`
- `sleepable helper bpf_copy_from_user#`
- `kernel func bpf_copy_from_user_str is sleepable within IRQ-disabled region`
- `cannot restore irq state out of order`
- `expected an initialized`
- `expected uninitialized`
- `Unreleased reference id=1`
- `sleepable global function`
- `function calls are not allowed`
- GPL license section present: yes.
