# Research: sources/linux/arch/powerpc/kvm/book3s_32_sr.S

## Purpose
This assembly file defines the 32-bit Book3S PR guest/host segment-switch macros used by low-level entry code. It loads guest segment registers and clears BATs on guest entry, then restores host BATs and segment context on exit.

## Important APIs/data structures
The file exports macros rather than callable symbols: `LOAD_GUEST_SEGMENTS` and `LOAD_HOST_SEGMENTS`. It uses the shadow vCPU save area fields such as `SVCPU_SR`, `SVCPU_CR`, `SVCPU_XER`, `SVCPU_CTR`, and `SVCPU_LR`, plus the static `BATS` save area and the host `current->mm` pointer reachable through `r2`.

## Control flow
On entry, `LOAD_GUEST_SEGMENTS` writes all 16 guest SR values into hardware with `mtsr` and zeroes all BATs to avoid stale host large mappings. On exit, `LOAD_HOST_SEGMENTS` restores BAT register pairs from the saved `BATS` array, programs upper segment values 0xc-0xf directly, temporarily enables `MSR_DR`, calls `switch_mmu_context()` to rebuild the rest of the host segment state, then disables data translation again before resuming the broader exit path.

## Dependencies
The macros assume the calling convention of the surrounding Book3S entry code: specific register contents, shadow-vCPU layout constants, and helper macros like `SAVE_GPR`, `REST_GPR`, and `LOAD_REG_IMMEDIATE`. They also depend on `switch_mmu_context()` and on the BAT save area being maintained elsewhere.

## Integration points
These macros are pulled into the actual guest entry/exit assembly path for 32-bit PR KVM. They are tightly coupled with `book3s_32_mmu_host.c`, which maintains the shadow SR values they load into hardware.

## Risks
This code runs with translation mostly off, so register and MMU-state assumptions are strict. The temporary enablement of `MSR_DR` around `switch_mmu_context()` is especially sensitive: clobbered registers or a wrong stack state there would crash the host exit path.

## Test/build signals
The main signal is successful assembly and correct inclusion by the surrounding entry path. Runtime validation is guest entry/exit on 32-bit PR KVM with correct BAT clearing and host context restoration, especially across context switches and segment-heavy workloads.
