# Research: sources/linux/arch/mips/kvm/entry.c

## Purpose
This file dynamically assembles the MIPS guest entry, exception, TLB refill, and return stubs used by KVM. Instead of static assembly, it generates per-CPU/per-build code sequences with `uasm` so the stubs match host capabilities like GuestID, EBase write-gate behavior, hardware page-table walker support, and available scratch registers.

## Important APIs/Data Structures
- `kvm_mips_entry_setup()` chooses scratch CP0 registers used to hold the VCPU pointer and temporary state.
- `kvm_mips_build_vcpu_run()` builds the top-level guest entry function.
- `kvm_mips_build_enter_guest()` builds the common path that restores guest architectural state and executes `eret`.
- `kvm_mips_build_tlb_refill_exception()` assembles the fast-path guest TLB refill vector.
- `kvm_mips_build_exception()` builds first-level guest exception vectors that branch into the common exit path.
- `kvm_mips_build_exit()`, `kvm_mips_build_ret_from_exit()`, `kvm_mips_build_ret_to_guest()`, and `kvm_mips_build_ret_to_host()` implement exit handling and dispatch based on the return value from `kvm_mips_handle_exit()`.
- Scratch state is coordinated through `scratch_vcpu[]`, `scratch_tmp[]`, and temporary storage in the host `pt_regs` frame.

## Control Flow
- `kvm_mips_entry_setup()` prefers KScratch registers over hardcoded fallbacks and avoids any register already reserved for `pgd_reg`.
- The generated `vcpu_run` prologue saves host callee-saved registers, host status, and scratch state, stores host stack and GP into `vcpu->arch`, installs guest EBase, and switches CP0 status toward guest-user execution before tail-calling the common enter sequence.
- `kvm_mips_build_enter_guest()` writes guest EPC, swaps in the KVM GPA page-table root, enables guest mode by setting `GuestCtl0.GM`, optionally installs GuestID or root ASID state, restores guest GPRs/HI/LO, and exits to the guest with `eret`.
- The generated TLB refill vector is highly optimized: it saves guest temporaries, retrieves the VCPU pointer from scratch state, performs either Loongson-specific direct page-table operations or generic `tlbex`-style refill steps, restores guest registers, and returns immediately to the guest.
- The common exit path saves the full guest register set, captures EPC/BadVAddr/Cause/BadInstr state into `vcpu->arch`, switches back to Linux EBase and host page-table roots, clears guest mode, restores enough host execution context to call C code, and jumps into `kvm_mips_handle_exit()`.
- After the C handler returns, `kvm_mips_build_ret_from_exit()` branches either back into the guest restore path or out to the host caller.

## Dependencies
- Built on `asm/uasm.h` and `asm/tlbex.h` for dynamic instruction emission and TLB helper fragments.
- Uses architecture register definitions from `asm/mipsregs.h`, `asm/regdef.h`, and `asm/msa.h`.
- Relies on KVM runtime structures such as `struct kvm_vcpu_arch` field offsets and host globals like `ebase` and `hwrena`.
- Calls back into `kvm_mips_handle_exit()` implemented in `mips.c`.

## Integration Points
- `mips.c` uses these builders during VCPU creation to populate the per-VCPU guest exception page and `vcpu_run` entrypoint.
- The generated code bridges guest execution with the higher-level exit dispatcher, MMU state in `mmu.c`, and TLB helpers in `tlb.c`.
- Trace and FPU/MSA restore behavior are shaped by the C-side handler that this file transfers control to.

## Risks
- This code is architecture-critical and relies on exact field offsets and hazard ordering; even small struct layout or CP0 sequencing mistakes would break guest entry or exit catastrophically.
- The file has many capability-dependent branches (`cpu_has_guestid`, `cpu_has_htw`, `cpu_has_ebase_wg`, `cpu_has_msa`, Loongson64), so behavior changes substantially across CPU families.
- FPU/MSA CSR handling is intentionally careful because restoring those CSRs can itself fault; the entry/exit stubs must preserve the assumptions used later by the die notifier in `mips.c`.
- Because the code is generated rather than handwritten assembly, debugging requires understanding both the builder logic and the emitted instruction stream.

## Test/Build Signals
- `mips.c` dumps the generated handlers with `dump_handler()`, providing a concrete inspection artifact for build-time or boot-time debugging.
- Successful VCPU creation depends on these builders producing executable code that survives `flush_icache_range()` and executes without immediate exception recursion.
- The presence of separate generated refill, exception, and run handlers is a strong integration signal that `entry.c` is active and wired correctly.
