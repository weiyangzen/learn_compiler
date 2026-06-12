# Research: sources/linux/arch/mips/kvm/msa.S

## Purpose
This assembly file implements low-level save/restore helpers for MIPS SIMD Architecture state. It is the vector-state counterpart to `fpu.S` and supports both full MSA context switches and the special case where FPU state is already live and only the upper MSA lanes need restoring.

## Important APIs/Data Structures
- `__kvm_save_msa` stores the full 128-bit vector register file into the VCPU FPR-backed save area.
- `__kvm_restore_msa` restores the full vector register file.
- `__kvm_restore_msa_upper` restores only the upper 64 bits of each vector register, preserving the lower half already loaded through FPU state.
- `__kvm_restore_msacsr` restores the saved `MSA_CSR`.
- The helper macro `kvm_restore_msa_upper` handles endian and word-size differences when reconstructing upper lanes.

## Control Flow
- Full save and restore are straightforward register-file sweeps over vector registers 0 through 31.
- The upper-half restore helper selects a different load/insert sequence on 64-bit, little-endian 32-bit, and big-endian 32-bit builds.
- `__kvm_restore_msacsr` loads the cached control/status value and writes it with `_ctcmsa`.

## Dependencies
- Depends on offset and macro headers `asm/asm-offsets.h` and `asm/asmmacro.h`.
- Called from MSA ownership logic in `mips.c`, especially `kvm_own_msa()`, `kvm_lose_fpu()`, and the guest reentry path.

## Integration Points
- `mips.c` uses `__kvm_restore_msa_upper` when guest FPU state is already active and only the extra MSA lane state must be reinstated.
- As with `fpu.S`, the exact location of the CSR-write instruction is part of a contract with `kvm_mips_csr_die_notify()`, which may step over a faulting restore when guest cause bits demand it.

## Risks
- Endianness-sensitive upper-lane reconstruction is easy to get wrong and would corrupt guest vector state in a non-obvious way.
- The die-notifier dependency on `__kvm_restore_msacsr` instruction offsets constrains future edits.
- This file assumes MSA hardware support and must only be reached from guarded paths that enabled MSA in hardware.

## Test/Build Signals
- Built only when `CONFIG_CPU_HAS_MSA` selects `msa.o` in the Makefile.
- Stable guest vector/FPU state across exits is the primary correctness signal.
- Spurious MSA FP exceptions during CSR restore are expected only in the narrow case explicitly handled by the die notifier.
