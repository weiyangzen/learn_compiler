# Research: sources/linux/arch/powerpc/include/asm/Kbuild

## Purpose
Kbuild metadata for exported/generated PowerPC asm headers. It tells the header-install/build machinery which headers are generated locally and which should reuse asm-generic copies.

## Important APIs/Data Structures
Important entries are `generated-y += syscall_table_32.h`, `syscall_table_64.h`, `syscall_table_spu.h`, and `generic-y += agp.h`, `mcs_spinlock.h`, `qrwlock.h`, `ring_buffer.h`, `early_ioremap.h`.

## Control Flow
During kernel build and header export, Kbuild consumes these lists to generate syscall tables and to wire generic headers into the PowerPC asm include set. There is no runtime behavior.

## Dependencies
Depends on the Linux Kbuild system and the scripts that produce generated syscall table headers. It also depends on asm-generic providing the generic header fallbacks named here.

## Integration Points
Sits at the interface between `arch/powerpc/include/asm` and the global kernel build. It affects what downstream code sees when including installed or generated architecture headers.

## Risks
Wrong list entries lead to missing generated headers, stale exported ABI headers, or accidental divergence from asm-generic. Because the file is tiny, mistakes are easy to miss until a wider build hits them.

## Test/Build Signals
Build-time signals are header export success and generation of the syscall table headers. Cross-arch or `headers_install` builds are the best checks because this file has no direct runtime signal.
