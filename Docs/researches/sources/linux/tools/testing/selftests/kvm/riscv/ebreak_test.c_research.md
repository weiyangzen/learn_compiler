# Research: sources/linux/tools/testing/selftests/kvm/riscv/ebreak_test.c

## Purpose
Tests RISC-V `ebreak` behavior with KVM guest debug enabled and disabled. It verifies that the first breakpoint exits to userspace as `KVM_EXIT_DEBUG`, while a later breakpoint can be handled inside the guest by an installed exception handler.

## Important APIs/Data Structures
- `LABEL_ADDRESS(v)` computes label addresses for inline assembly labels.
- `sw_bp_1` and `sw_bp_2` are labels around two uncompressed `ebreak` instructions in guest code.
- `sw_bp_addr` records the EPC observed by the guest breakpoint handler.
- `guest_breakpoint_handler()` stores `regs->epc` and advances EPC by 4.
- `main()` configures guest debug, checks the debug exit PC, disables debug, and verifies guest completion.

## Control Flow
The guest executes two explicit 4-byte `ebreak` instructions. With guest debug enabled, the first `ebreak` exits to the VMM; the host asserts `KVM_EXIT_DEBUG` and PC equal to `sw_bp_1`, then advances PC past it. The host disables debug controls and reruns the vCPU. The second `ebreak` is handled by the guest exception handler, which records `sw_bp_2` and skips the instruction. Guest code asserts the recorded address and reports done.

## Dependencies
Includes KVM utility and ucall common headers. Uses RISC-V vector-table initialization, exception handler installation, guest debug ioctl wrapper, and vCPU register get/set helpers.

## Integration Points
Exercises common VM creation, RISC-V vector exception infrastructure, and ucall completion. It also validates host-side debug control integration with guest-side exception handling.

## Risks
The test uses `.option norvc` so each `ebreak` is 4 bytes; EPC advancement assumes that fixed size. If compressed instruction handling changes or labels are optimized unexpectedly, PC assertions would fail. Requires `KVM_CAP_SET_GUEST_DEBUG`.

## Test/Build Signals
Skip signal is missing guest-debug capability. Pass signal is first run exiting with `KVM_EXIT_DEBUG`, correct PC at `sw_bp_1`, and final `UCALL_DONE`.
