# Research: sources/linux/tools/testing/selftests/kvm/arm64/debug-exceptions.c

## Purpose
`debug-exceptions.c` stress-tests arm64 guest debug exception handling under KVM. It covers software breakpoints, hardware breakpoints, watchpoints, single-step exceptions, OS Lock effects, linked context breakpoints/watchpoints, and userspace-driven single stepping through `KVM_GUESTDBG_SINGLESTEP`.

## Important APIs/data structures
The file defines debug control bit macros for MDSCR, DBGBCR, DBGWCR, and SPSR. `GEN_DEBUG_WRITE_REG()` emits indexed writers for breakpoint/watchpoint value/control registers. Guest state variables such as `sw_bp_addr`, `hw_bp_addr`, `wp_data_addr`, `svc_addr`, and `ss_addr[]` record exception observations. Key functions include `reset_debug_state()`, `install_hw_bp()`, `install_wp()`, `install_hw_bp_ctx()`, `install_wp_ctx()`, `install_ss()`, `guest_code()`, exception handlers, `test_guest_debug_exceptions_all()`, and `test_single_step_from_userspace()`.

## Control flow
`main()` creates a probe VM, reads `ID_AA64DFR0_EL1`, requires debug architecture version at least 6, parses single-step iterations, then runs all guest debug exception combinations and userspace single-step testing. Guest debug testing installs descriptor-table handlers, passes selected breakpoint/watchpoint numbers as vCPU args, and expects `GUEST_DONE`. Userspace single-step testing alternates guest bare ucalls, `vcpu_guest_debug_set()`, `KVM_EXIT_DEBUG`, and PC validation between labels.

## Dependencies
The test depends on `test_util.h`, `kvm_util.h`, `processor.h`, `linux/bitfield.h`, arm64 debug sysregs, KVM guest debug UAPI, and exception-handler installation helpers.

## Integration points
`Makefile.kvm` builds it as `arm64/debug-exceptions`. It integrates tightly with the selftests arm64 processor library for descriptor tables and with KVM userspace debug controls.

## Risks
The test depends on host-reported numbers of breakpoints, watchpoints, and context-aware breakpoints. Single-step code intentionally avoids normal ucall atomics while stepping because exclusive-monitor state can be disrupted on exception return. OS Lock semantics and linked breakpoint behavior are architectural edge cases that can vary if ID register interpretation changes.

## Test/build signals
Skip occurs if required debug architecture support or at least two breakpoints are unavailable. Pass requires each debug exception to record the expected PC/address and userspace single-step exits to advance through expected PCs.
