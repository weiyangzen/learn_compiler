# Research: sources/linux/arch/x86/lib/iomem.c

## Purpose
Implements x86 memory-mapped I/O copy and fill helpers, choosing between string-instruction copies and byte-wise unrolled accesses based on confidential-computing platform requirements.

## Important APIs/Data Structures
- Public exports are `memcpy_fromio()`, `memcpy_toio()`, and `memset_io()`.
- Internal helpers include `rep_movs()`, `string_memcpy_{fromio,toio}()`, and unrolled byte-wise variants.
- Integrates with KMSAN via `kmsan_unpoison_memory()` and `kmsan_check_memory()`.

## Control Flow
- Read/write entry points branch on `cc_platform_has(CC_ATTR_GUEST_UNROLL_STRING_IO)` to choose unrolled byte accesses instead of string instructions.
- String-based read/write helpers align odd IO addresses with byte/word moves before bulk `rep movsl`.
- `memset_io()` either runs a byte-wise loop for confidential-computing constraints or falls back to normal `memset` on the IO mapping.

## Dependencies
- Includes string, module/export, io, and KMSAN headers.
- Depends on IO accessors `readb()` / `writeb()` and confidential-computing platform attributes.

## Integration Points
- Exported for generic drivers and architecture code needing MMIO-safe bulk operations.
- Confidential-computing policy affects whether architectural string instructions may be used against guest-exposed IO mappings.

## Risks
- Using normal `memset` on IO memory is explicitly called out as imperfect for access patterns; this is a known tradeoff.
- String instructions against IO can be problematic on some platforms, hence the unrolled fallback gate.
- KMSAN annotations must stay paired correctly so device reads are not treated as uninitialized and device writes do not leak uninitialized kernel memory.

## Test/Build Signals
- Exported symbols see broad driver usage.
- Runtime validation includes MMIO correctness on both normal and confidential-computing platforms plus KMSAN signal quality.
