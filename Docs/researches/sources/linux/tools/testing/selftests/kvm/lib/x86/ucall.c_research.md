# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/ucall.c

## Purpose
Implements the x86 transport for common KVM selftest ucalls using port I/O to `0x1000`.

## Important APIs/Data Structures
- `UCALL_PIO_PORT` is the fixed I/O port used to exit to userspace.
- `ucall_arch_do_ucall()` performs an `in` instruction with the ucall HVA/GVA value in `RDI`.
- `ucall_arch_get_ucall()` recognizes `KVM_EXIT_IO` on the ucall port and returns the guest-provided pointer from `RDI`.

## Control Flow
Guest code calls the common ucall layer, which invokes `ucall_arch_do_ucall()`. The assembly saves nonvolatile registers plus input registers, executes `in`, and restores them. Host-side decoding checks the run exit reason and port, fetches vCPU registers, and returns `regs.rdi` to the common layer.

## Dependencies
Includes `kvm_util.h`. Depends on x86 port I/O exits, KVM register get/set helpers, and the common ucall allocator/decoder in `ucall_common.c`.

## Integration Points
All x86 tests that use `GUEST_SYNC`, `GUEST_DONE`, `GUEST_ASSERT`, or `GUEST_PRINTF` use this file as their ucall transport. The extra register preservation exists for nested L2 ucalls that may land in L1 and clobber registers.

## Risks
The transport assumes I/O exits on port `0x1000` are not otherwise used by the test. The L2 clobber workaround is intentionally broad and assembly-sensitive. Host code must only treat `RDI` as a ucall pointer when the exit matches the configured port.

## Test/Build Signals
Runtime signal is host `get_ucall()` successfully receiving x86 guest ucalls. Build signal is x86 assembler accepting the register-save inline assembly.
