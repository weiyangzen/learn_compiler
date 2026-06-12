# Research: sources/linux/arch/powerpc/kvm/book3s_64_slb.S

## Purpose
This assembly file defines the 64-bit Book3S PR SLB-switch macros used during guest entry and exit. It loads the guest shadow SLB into hardware on entry and restores the host’s bolted SLB state on exit.

## Important APIs/data structures
The file exports the `LOAD_GUEST_SEGMENTS` and `LOAD_HOST_SEGMENTS` macros. It relies on the guest shadow SLB embedded in the shadow vCPU area (`SVCPU_SLB`, `SVCPU_SLB_MAX`) and on the host PACA SLB shadow save area pointed to by `PACA_SLBSHADOWPTR`.

## Control flow
On entry, the macro optionally shrinks the host SLB shadow under LPAR firmware, clears all active SLB entries, then iterates over the guest shadow SLB array and issues `slbmte` for each valid entry. On exit, it again clears active SLB entries, restores the host’s bolted entries from the PACA SLB shadow save area, and synchronizes with `isync`/`sync` before the rest of the host exit path resumes.

## Dependencies
The file depends on feature-fixup macros from `<asm/feature-fixups.h>`, endian-safe load macros from `<asm/asm-compat.h>`, and constants such as `SLB_NUM_BOLTED` and `SLBSHADOW_SAVEAREA` defined in surrounding architecture headers.

## Integration points
These macros are consumed by the 64-bit PR entry/exit assembly path. They pair with `book3s_64_mmu_host.c`, which prepares the guest shadow SLB contents that this file loads into hardware.

## Risks
The code assumes exact shadow layout and bolted-entry semantics. If PACA offsets or the shadow-vCPU SLB encoding changes, entry or exit can restore the wrong host segments or run the guest with stale SLB state. Since it operates around guest transitions, failures are likely catastrophic.

## Test/build signals
The file should assemble cleanly in PR-capable 64-bit Book3S builds. Runtime validation is guest entry/exit with correct SLB behavior, especially on LPAR systems where the firmware-specific shadow-size bookkeeping is active.
