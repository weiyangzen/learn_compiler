# Research: sources/linux/arch/powerpc/include/asm/feature-fixups.h

## Purpose
Defines the assembly and inline-assembly machinery that emits alternative instruction sequences and fixup tables for CPU, MMU, firmware, and mitigation features.

## Important APIs/data structures
Important macro families include `BEGIN_FTR_SECTION`/`END_FTR_SECTION*`, `BEGIN_MMU_FTR_SECTION`/`END_MMU_FTR_SECTION*`, `BEGIN_FW_FTR_SECTION`/`END_FW_FTR_SECTION*`, `ASM_FTR_IF*`, `ASM_MMU_FTR_IF*`, and mitigation fixup emitters such as `STF_ENTRY_BARRIER_FIXUP_SECTION`, `ENTRY_FLUSH_FIXUP_SECTION`, `RFI_FLUSH_FIXUP_SECTION`, and `NOSPEC_BARRIER_FIXUP_SECTION`. C-visible externs include fallback variables and start/stop symbols for the emitted fixup sections.

## Control flow
At assembly time, macros emit the primary instruction sequence, the alternate sequence, and a metadata record containing masks, expected values, and relative offsets to both code bodies. Boot-time or runtime fixup code then walks those sections and patches the chosen alternative based on CPU, MMU, or firmware feature state. Separate mitigation fixup sections mark patchable barrier/flush slots.

## Dependencies
Depends on `asm/asm-const.h`, optional `linux/types.h`, and many config switches including `CONFIG_PPC64` and `CONFIG_CC_IS_CLANG`.

## Integration points
This header is a cornerstone for PowerPC alternative instruction patching, mitigation enablement, and feature-dependent assembly selection across the architecture.

## Risks
The offset math, section ordering, and size checks are delicate. Any mistake in emitted metadata or slot sizing can patch the wrong instructions or break security mitigations.

## Test/build signals
Build signals include successful assembly of alternative sections under both GCC and Clang. Runtime confidence comes from correct feature patching, barrier insertion, and stable boot on CPUs with different capability sets.
