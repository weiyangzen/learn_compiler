# Research: sources/linux/arch/x86/include/asm/processor-flags.h

## Purpose
Defines x86 processor-flag and CR3-layout helpers that the rest of the architecture uses when interpreting VM86 state, PCID bits, SME encryption, PTI PCID tagging, and no-flush CR3 writes.

## Important APIs/Data Structures
- `X86_VM_MASK` either aliases `X86_EFLAGS_VM` or collapses to zero when VM86 support is disabled.
- `CR3_ADDR_MASK`, `CR3_PCID_MASK`, and `CR3_NOFLUSH` encode the architecture-specific interpretation of CR3 for 64-bit versus 32-bit builds.
- The long comment is part of the contract: it documents how PCID, PAE alignment, SME encryption bits, and LAM bits interact inside CR3.
- `X86_CR3_PTI_PCID_USER_BIT` exists only when PTI is configured, documenting which PCID bit x86 uses to distinguish user-space PCID state.

## Control Flow
The main branch is architecture width. On x86-64, the masks strip PCID and SME-encryption state while preserving the address portion and exposing the no-flush bit; on 32-bit, the address mask simply stays broad enough for PAE systems.

## Dependencies
- Includes: `<uapi/asm/processor-flags.h>`, `<linux/mem_encrypt.h>`.
- Configuration gates visible in this header: `CONFIG_VM86`, `CONFIG_X86_64`, `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`.

## Integration Points
- Consumed by CR3 read/write helpers, PTI code, address-space switching logic, and any code that needs the physical address of the top-level table from a CR3 snapshot.

## Risks
- CR3 encoding is security- and correctness-sensitive; wrong masks can flush the wrong context, drop SME state, or derive bogus table addresses.

## Test/Build Signals
- Coverage should include x86-64 with PCID/PTI/SME-style configurations and 32-bit PAE builds.
