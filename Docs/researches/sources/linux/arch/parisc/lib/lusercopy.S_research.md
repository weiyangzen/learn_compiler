# Research: sources/linux/arch/parisc/lib/lusercopy.S

## Purpose
- Provides PA-RISC assembly fast paths for fault-tolerant byte clearing and memory copying across spaces.
- Supplies the core `pa_memcpy` engine used by higher-level user-copy and kernel `memcpy` wrappers.

## Important APIs/Data Structures
- `lclear_user(void *to, unsigned long n)` clears a user buffer in space register `sr3` and returns the number of bytes not cleared after a fault.
- `pa_memcpy(void *dstp, const void *srcp, unsigned long len)` copies between source space `sr1` and destination space `sr2`, returning the number of bytes not copied.
- Exception-table annotations (`ASM_EXCEPTIONTABLE_ENTRY`) tie individual faulting load/store instructions to fixup labels that convert faults into short-copy return counts.
- Register aliases near the top document the calling convention and temporary register ownership for the copy state machine.

## Control Flow
- `lclear_user` is a simple decrementing byte loop. On a store fault, the exception fixup jumps to label `2`, adjusts the remaining count, and returns it in `%r28`.
- `pa_memcpy` first computes `end = dst + len`, handles tiny copies with a byte loop, then chooses aligned fast paths when source and destination share alignment.
- On 64-bit kernels it prefers a 32-byte unrolled `ldd/std` loop when 64-bit alignment is achievable, then falls back to 4-byte word loops and finally byte copies.
- If source and destination align differently, it byte-aligns the destination, saves the original pointers, then enters a shift-and-merge path that reconstructs aligned destination words from misaligned source words using `%sar` and `shrpw`.
- All major load/store sites have exception-table fixups. Fault handlers branch to `.Lcopy_done` or `.Lcda_rdfault`, recompute the source/destination progress, and finish via the byte loop or direct return with `end - dst` bytes remaining.

## Dependencies
- Includes PA-RISC assembly and linkage support from `<asm/assembly.h>`, `<asm/errno.h>`, and `<linux/linkage.h>`.
- Assumes callers preload the correct source/destination space registers (`sr1`, `sr2`, `sr3`) before entry.
- Depends on the kernel exception-table machinery to recover from user faults without crashing the kernel.

## Integration Points
- `pa_memcpy` is called from `arch/parisc/lib/memcpy.c` for `raw_copy_to_user`, `raw_copy_from_user`, and kernel `memcpy`.
- `lclear_user` is the low-level primitive for clearing user memory ranges while respecting access faults.
- The ABI contract of returning “bytes not transferred” matches Linux uaccess expectations and allows higher layers to propagate partial-copy semantics.

## Risks
- The implementation is highly tuned and manually scheduled; small register or fixup mistakes would corrupt data or return incorrect residual lengths.
- It relies on space-register setup by callers, so misuse outside the intended wrappers can copy to or from the wrong address space.
- The unaligned shift-and-merge path is the most fragile section because it mixes saved progress accounting, `%sar` state, and separate read-fault versus write-fault fixups.

## Test/Build Signals
- Build signals are successful assembly and correct exception-table emission for both 32-bit and `CONFIG_64BIT` variants.
- Runtime signals are correct short-copy residual counts, fault recovery during user copies, and measurable throughput improvements over byte-at-a-time copies.
- Regressions would show up as `copy_to_user`/`copy_from_user` corruption, crashes on bad user pointers, or broken `memcpy` behavior inside the kernel.
