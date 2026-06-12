# Research: sources/linux/arch/um/include/asm/tlbflush.h

## Purpose
- Supplies UML-specific architecture glue for `tlbflush.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `flush_tlb_page`, `flush_tlb_range`, `flush_tlb_kernel_range`, `um_tlb_sync`, `flush_tlb_all`, `flush_tlb_mm`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `flush_tlb_page`, `flush_tlb_range`, `flush_tlb_kernel_range`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `linux/mm.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/mm.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
