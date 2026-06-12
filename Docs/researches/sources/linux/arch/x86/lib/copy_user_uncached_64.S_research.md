# Research: sources/linux/arch/x86/lib/copy_user_uncached_64.S

## Purpose
Implements `copy_to_nontemporal`, a fault-aware copy from user memory into kernel memory using uncached/non-temporal stores where possible.

## Important APIs/Data Structures
- Exports `copy_to_nontemporal`.
- Uses `movnti` for aligned 32-bit and 64-bit stores, `sfence` before falling back to cached subword tails, and extensive `_ASM_EXTABLE_UA` fixups.

## Control Flow
- The routine first aligns the destination with byte/word/dword handling, then runs a 64-byte unrolled loop of four loads plus four NT stores repeated twice.
- For smaller tails it drops to 8-byte NT stores, optional 4-byte NT store, then cached 2-byte/1-byte stores.
- Fault fixups distinguish between read faults before stores, write faults after some stores, alignment faults, and the “last 4 bytes” special case, always converting the state back into a remaining-byte count in `%eax`.

## Dependencies
- Includes export/linkage/objtool support and `asm/asm.h`.
- Depends on NT-store semantics and x86 exception-table machinery.

## Integration Points
- Used when copying from user memory into destinations where cache pollution should be minimized, such as special kernel buffers.
- Built into 64-bit x86 library selection.

## Risks
- Mixed cached and non-temporal stores plus fine-grained fixups make fault accounting complex.
- Missing or misplaced `sfence` could affect visibility/ordering of NT writes.
- Assumes only certain aligned store sizes have useful non-temporal forms.

## Test/Build Signals
- Built on 64-bit x86 and exported.
- Runtime verification requires both successful copies and injected user/destination fault coverage to validate leftover-byte reporting.
