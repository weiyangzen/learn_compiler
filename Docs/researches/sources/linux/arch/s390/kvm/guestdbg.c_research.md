# Research: sources/linux/arch/s390/kvm/guestdbg.c

## Purpose
`guestdbg.c` implements s390 KVM guest debugging support on top of PER facilities. It imports hardware breakpoint/watchpoint definitions from userspace, patches guest PER control registers, interprets resulting PER events, and decides whether to inject guest PER interruptions or exit to userspace with `KVM_EXIT_DEBUG`.

## Important APIs/Data Structures
- PER register management: `kvm_s390_backup_guest_per_regs()`, `kvm_s390_restore_guest_per_regs()`, `kvm_s390_patch_guest_per_regs()`.
- Breakpoint/watchpoint state: `kvm_s390_import_bp_data()`, `kvm_s390_clear_bp_data()`.
- Exit preparation and event handling: `kvm_s390_prepare_debug_exit()`, `kvm_s390_handle_per_ifetch_icpt()`, `kvm_s390_handle_per_event()`.
- Internal helpers: `extend_address_range()`, `enable_all_hw_bp()`, `enable_all_hw_wp()`, `find_hw_bp()`, `any_wp_changed()`, `per_fetched_addr()`, `filter_guest_per_event()`, `debug_exit_required()`.

## Control Flow
- Userspace breakpoint metadata is imported by `kvm_s390_import_bp_data()`, which separates write watchpoints from instruction breakpoints, allocates per-entry architecture state, and optionally snapshots watched memory for later comparison.
- Before running the guest, `kvm_s390_patch_guest_per_regs()` modifies saved guest control registers to enable the needed PER event classes and ranges for single-step and hardware breakpoint/watchpoint support.
- When PER-related intercepts happen, `debug_exit_required()` decides whether a userspace debug exit is needed by matching the event code against configured breakpoints/watchpoints and current PSW/PER addresses.
- `kvm_s390_handle_per_ifetch_icpt()` is the fast path for PER instruction-fetch intercepts; it may queue a debug exit, still inject a guest PER exception if the guest enabled it, or filter the event entirely.
- `kvm_s390_handle_per_event()` handles generic PER program interruptions, filters guest-visible events according to the guest's own PER controls, and adjusts space-switch indications when only debugger-generated PER state remains.

## Dependencies
- Core KVM guest-debug structures from `linux/kvm_host.h`.
- `gaccess.h` for reading guest instructions and watched memory.
- `kvm-s390.h` for guest-debug feature predicates and PSW/SIE register access.

## Integration Points
- `intercept.c` calls the PER handlers when program or ifetch intercept state indicates debugger-related PER activity.
- Imported breakpoint/watchpoint definitions originate from userspace `KVM_SET_GUEST_DEBUG`.
- The file bridges host-driven debug instrumentation and guest-visible PER behavior, making sure debugger state does not fully override legitimate guest PER settings.

## Risks
- PER address calculation is tricky, especially around EXECUTE/EXECUTE RELATIVE LONG, suppressed instructions, and wraparound address ranges.
- Watchpoint change detection is sampling-based: it compares current memory against a saved snapshot and can miss cases where backup failed or memory changed back.
- The code intentionally merges debugger-generated and guest-generated PER behavior; filtering mistakes could either hide guest PER events or over-report debugger exits.
- Several limits are hard-coded (`MAX_BP_COUNT`, `MAX_WP_SIZE`), so large user requests fail early.

## Test/Build Signals
- Build/runtime confidence comes from the explicit split between guest PER injection and `KVM_EXIT_DEBUG`, plus strong use of helper predicates like `guestdbg_sstep_enabled()` and `guestdbg_hw_bp_enabled()`.
- The file performs dynamic memory allocation and direct guest reads during debug setup, giving natural failure points that propagate back to userspace.
- No direct tests are present; expected validation comes from single-step, breakpoint, watchpoint, and mixed guest-debug/PER workloads.
